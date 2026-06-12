# Research: sources/linux/tools/power/pm-graph/config/standby-dev.cfg

## Purpose
This sleepgraph profile runs an S1/standby test with dev/source-call timeline overlays and without full callgraph output.

## Important APIs/Data Structures
Key settings are `mode: standby`, output directory ending `-dev`, `rtcwake: 15`, `dev: true`, `proc: false`, `callgraph: false`, `mindev: 1`, and `timeprec: 3`.

## Control Flow
The config is declarative. Sleepgraph enables dev timeline instrumentation for a single standby suspend/resume cycle and generates a normal-sized HTML report.

## Dependencies
It depends on standby support, rtcwake, ftrace/kprobe support for dev mode, and root permissions.

## Integration Points
Installed by the Makefile and used as a middle-weight standby diagnostic profile between generic and callgraph modes.

## Risks
Dev instrumentation depends on available kernel symbols and can miss events if the symbol set differs. `mindev: 1` hides sub-millisecond device blocks.

## Test/Build Signals
Run with `sleepgraph.py -config config/standby-dev.cfg`; verify standby succeeds, dev overlays appear, full callgraph data is absent, and output directory naming matches the template.
