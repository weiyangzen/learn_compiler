# Research: sources/linux/tools/power/pm-graph/config/freeze-dev.cfg

## Purpose
This sleepgraph profile runs an S2/freeze suspend test with dev/source-call timeline overlays enabled but full callgraph disabled.

## Important APIs/Data Structures
Key settings are `mode: freeze`, output directory ending `-dev`, `rtcwake: 15`, `dev: true`, `proc: false`, `callgraph: false`, `mindev: 1`, `mincg: 1`, and `timeprec: 3`.

## Control Flow
There is no executable control flow. Sleepgraph uses these values to configure a freeze run, enable function/source-call timeline data, skip full callgraph expansion, and generate millisecond-precision output.

## Dependencies
It depends on freeze suspend support, rtcwake, ftrace/kprobe support for dev mode, and root privileges.

## Integration Points
Installed by the Makefile. It is a lighter diagnostic alternative to `freeze-callgraph.cfg` when users want visible source-call timing without massive callgraph HTML.

## Risks
Dev mode requires matching kernel symbols and can still perturb timing. With `mindev: 1`, sub-millisecond device events are hidden. Callgraph-specific settings remain present but inactive.

## Test/Build Signals
Run with `sleepgraph.py -config config/freeze-dev.cfg` and verify freeze succeeds, dev entries appear, callgraph sections are absent, and output size stays manageable.
