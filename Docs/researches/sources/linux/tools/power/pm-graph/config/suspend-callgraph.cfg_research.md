# Research: sources/linux/tools/power/pm-graph/config/suspend-callgraph.cfg

## Purpose
This sleepgraph profile captures a full callgraph for an S3 suspend-to-memory test.

## Important APIs/Data Structures
Settings include `mode: mem`, output directory ending `-cg`, `rtcwake: 15`, `dev: false`, `callgraph: true`, `maxdepth: 5`, `mindev: 0.001`, `mincg: 1`, and `timeprec: 6`.

## Control Flow
The file is declarative. Sleepgraph performs a suspend-to-memory cycle, configures ftrace function graph capture to depth five, and emits high-precision callgraph-enhanced HTML.

## Dependencies
It depends on S3/mem suspend support, rtcwake, ftrace function graph tracing, root privileges, and enough trace buffer/output storage.

## Integration Points
Installed by the Makefile as the heavy diagnostic S3 profile. It complements `suspend.cfg` and `suspend-dev.cfg`.

## Risks
The comment says to run `config/suspend.cfg`, likely a copy/paste typo for this profile. Full callgraph capture can generate huge files and affect timing. Depth limiting to five can omit deeper latency sources.

## Test/Build Signals
Run on S3-capable hardware and verify callgraph sections, depth limiting, high timestamp precision, and no trace buffer loss.
