# Research: sources/linux/tools/power/pm-graph/config/freeze-callgraph.cfg

## Purpose
This sleepgraph profile captures a full callgraph for an S2/freeze suspend test, intended for detailed latency debugging with large output.

## Important APIs/Data Structures
The `[Settings]` section sets `mode: freeze`, an output directory ending `-cg`, `rtcwake: 15`, `mindev: 1`, `callgraph: true`, `mincg: 1`, `timeprec: 6`, and leaves dev/proc/x2 disabled.

## Control Flow
There is no executable flow. Sleepgraph reads the profile, performs a freeze suspend/resume test, captures callgraphs for timeline events, and emits high-precision timing output.

## Dependencies
It depends on freeze suspend support, rtcwake, ftrace function graph tracing, sufficient trace buffer/output storage, and root privileges.

## Integration Points
The Makefile installs this config into the pm-graph config directory. Users select it with `sleepgraph.py -config config/freeze-callgraph.cfg`.

## Risks
The file warns that output can exceed 30 MB. Full callgraph capture can perturb timing, fill trace buffers, or produce unwieldy HTML. Device timeline mode is disabled, so detailed source calls are through callgraph output rather than dev overlays.

## Test/Build Signals
Run on a controlled machine with freeze support and verify ftrace configuration, large HTML generation, result timing precision, and no trace buffer overruns.
