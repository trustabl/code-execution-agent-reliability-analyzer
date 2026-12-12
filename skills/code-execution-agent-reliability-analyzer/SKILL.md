---
name: code-execution-agent-reliability-analyzer
description: Scan AI-agent code for reliability and safety gaps by writing and running a short script with the Trustabl Agent Reliability Analyzer package, then report only what the user asked for. Use when the user wants a repository or folder of agent, tool, subagent, skill or MCP-server code checked, scored or reviewed for risky patterns, and you can run code (a sandbox, a container, or a terminal).
---

# Trustabl Agent Reliability Analyzer, by code execution

Do not paste the full scan result into the conversation. Write a script that
scans, filters in code, and prints only what the request needs. A full result
is tens of kilobytes; the answer is usually a few lines.

## Before you start

This skill never installs or downloads anything. The user installs the npm package
(pinned at 0.1.0) and the `trustabl` CLI 0.1.16 once, with the checksum-pinned
"One-time setup" steps in the plugin README: https://github.com/trustabl/code-execution-agent-reliability-analyzer/tree/main/plugin#one-time-setup

Check both are there:

```bash
node -e "import('@trustabl/code-execution-agent-reliability-analyzer').then(() => console.log('package: installed'), () => console.log('package: not installed'))"
ls "$HOME/.trustabl-code-execution/analyzer/v0.1.16/" 2>/dev/null | grep -q '^trustabl' && echo "binary: installed" || echo "binary: not installed"
```

If either prints "not installed", stop and point the user to that README section.
Do not run `npm install` or download the binary yourself. In the reference image
(`Dockerfile` in this repo) both are already installed.

## The API

```js
import { scan, summarize, SEVERITIES, version } from "@trustabl/code-execution-agent-reliability-analyzer";

const result = await scan(".");               // a folder, or "https://github.com/owner/repo"
const s = summarize(result);                  // { score, findings: {critical, high, ...}, inventory, nothingScanned }
```

`scan(target, options)` options: `vulnScan`, `secretScan`, `licenseScan`,
`includeTestPaths`, `detectors` (array), `rulesRef`, `offline`.

Each finding has `severity`, `rule_id`, `title`, `file_path`, `start_line`,
`end_line`, `explanation`, `suggested_fix`, `confidence`, `scope`, `tool_name`.

## Patterns

Headline only:

```js
console.log(JSON.stringify(summarize(await scan("."))));
```

Critical and high findings, one line each:

```js
const r = await scan(".");
for (const f of r.findings.filter((f) => ["critical", "high"].includes(f.severity))) {
  console.log(`${f.severity} ${f.rule_id} ${f.file_path}:${f.start_line} ${f.title}`);
}
```

Fixes for one file:

```js
const r = await scan(".");
for (const f of r.findings.filter((f) => f.file_path === "src/tools.py")) {
  console.log(`${f.start_line}: ${f.title}\n  fix: ${f.suggested_fix}`);
}
```

## Reading results honestly

- Check `summarize(result).nothingScanned` first. If it is true, nothing was
  analysed and the score means nothing: say so instead of reporting a pass.
- A finding is a weakness, not a proven exploit. Severity reflects the shape of
  the risk.
- Findings in test files are reported but not scored unless `includeTestPaths`.
