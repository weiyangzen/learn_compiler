# Research: sources/linux/tools/power/pm-graph/config/standby.cfg

## Purpose
This is the generic sleepgraph profile for an S1/standby suspend/resume test without dev overlays or callgraph tracing.

## Important APIs/Data Structures
Settings include `mode: standby`, output directory `standby-{hostname}-{date}-{time}`, `rtcwake: 15`, `addlogs: false`, `proc: false`, `dev: false`, `x2: false`, `mindev: 0.001`, `callgraph: false`, `mincg: 1`, and `timeprec: 3`.

## Control Flow
Sleepgraph reads the settings and runs a single standby test with automatic wakeup, then generates the standard timeline.

## Dependencies
It depends on platform standby support, rtcwake, root permissions, and sleepgraph's parser/rendering pipeline.

## Integration Points
Installed as the baseline standby profile. Users can switch to `standby-dev.cfg` or `standby-callgraph.cfg` for deeper instrumentation.

## Risks
Standby mode is not universally available. With logs disabled and callgraph/dev disabled, debugging detail is intentionally limited.

## Test/Build Signals
Run the config on a standby-capable system and verify mode selection, automatic resume, generated HTML, and no dev/callgraph sections.
