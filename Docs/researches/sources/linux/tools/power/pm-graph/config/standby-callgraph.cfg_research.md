# Research: sources/linux/tools/power/pm-graph/config/standby-callgraph.cfg

## Purpose
This sleepgraph profile captures a full callgraph for an S1/standby suspend test.

## Important APIs/Data Structures
Settings include `mode: standby`, output directory ending `-cg`, `rtcwake: 15`, `dev: false`, `callgraph: true`, `mindev: 1`, `mincg: 1`, and `timeprec: 6`.

## Control Flow
There is no code flow. Sleepgraph uses the profile to run a standby suspend/resume cycle and collect full function-graph callgraphs for events above the configured threshold.

## Dependencies
It depends on platform standby support, rtcwake, ftrace function graph tracing, root privileges, and enough storage for large output.

## Integration Points
Installed by the Makefile as the heavy diagnostic standby profile. It complements `standby.cfg` and `standby-dev.cfg`.

## Risks
Full callgraph output can be very large and can perturb timing. Not all systems support standby, so the configured mode may fail before tracing starts.

## Test/Build Signals
Run on standby-capable hardware and verify callgraph capture, high timestamp precision, and manageable trace buffer behavior.
