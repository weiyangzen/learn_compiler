# Research: sources/linux/tools/power/pm-graph/config/suspend-dev.cfg

## Purpose
This sleepgraph profile runs an S3 suspend-to-memory test with dev/source-call timeline overlays enabled and full callgraph disabled.

## Important APIs/Data Structures
Key settings are `mode: mem`, output directory ending `-dev`, `rtcwake: 15`, `dev: true`, `proc: false`, `callgraph: false`, `mindev: 1`, `mincg: 1`, and `timeprec: 3`.

## Control Flow
Sleepgraph reads the profile, runs one suspend/resume cycle, gathers dev timeline function data, and renders a millisecond-precision HTML timeline.

## Dependencies
It depends on mem suspend support, rtcwake, ftrace/kprobe support for dev instrumentation, and root privileges.

## Integration Points
Installed by the Makefile as the medium-detail S3 profile. It pairs with the generic and callgraph suspend configs.

## Risks
`mindev: 1` filters out sub-millisecond events. Dev mode can fail or lose detail when expected kernel symbols are absent. Callgraph options remain inactive.

## Test/Build Signals
Run `sleepgraph.py -config config/suspend-dev.cfg` and verify mem suspend/resume, dev overlays, no full callgraphs, and expected output directory naming.
