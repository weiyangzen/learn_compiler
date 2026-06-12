# Research: sources/linux/tools/power/pm-graph/config/freeze.cfg

## Purpose
This is the generic sleepgraph profile for an S2/freeze suspend test with neither dev timeline overlays nor full callgraph capture enabled.

## Important APIs/Data Structures
Settings include `mode: freeze`, output directory `freeze-{hostname}-{date}-{time}`, `rtcwake: 15`, `addlogs: false`, `srgap: false`, `proc: false`, `dev: false`, `x2: false`, `mindev: 0.001`, `callgraph: false`, `mincg: 1`, and `timeprec: 3`.

## Control Flow
The file is declarative. Sleepgraph reads it, performs one freeze suspend/resume cycle, wakes automatically, and creates the normal HTML timeline without extra callgraph/dev detail.

## Dependencies
It depends on kernel freeze support, rtcwake, root permissions, and sleepgraph config parsing.

## Integration Points
Installed by the pm-graph Makefile as the baseline freeze profile. It pairs with `freeze-dev.cfg` and `freeze-callgraph.cfg` for progressively heavier diagnostics.

## Risks
Minimal instrumentation may omit details needed for deep debugging. `addlogs: false` keeps HTML smaller but requires separate log files for raw investigation. Very short events are still included because `mindev` is low.

## Test/Build Signals
Run the profile and verify one freeze cycle, automatic resume, HTML generation, and no callgraph/dev overlays. Compare output directory naming against the template.
