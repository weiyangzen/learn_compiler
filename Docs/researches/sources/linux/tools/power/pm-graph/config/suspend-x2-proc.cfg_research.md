# Research: sources/linux/tools/power/pm-graph/config/suspend-x2-proc.cfg

## Purpose
This sleepgraph profile runs two back-to-back S3 suspend-to-memory tests while graphing user processes and CPU usage.

## Important APIs/Data Structures
Settings include `mode: mem`, output directory ending `-x2-proc`, `rtcwake: 15`, `proc: true`, `dev: false`, `x2: true`, `x2delay: 1000`, `predelay: 1000`, `postdelay: 1000`, `mindev: 1`, `callgraph: false`, and `timeprec: 3`.

## Control Flow
There is no direct code. Sleepgraph performs two suspend/resume cycles in one run, inserts configured delays before/between/after cycles, captures process activity, and renders the combined timeline.

## Dependencies
It depends on S3 suspend support, rtcwake, process tracing support in sleepgraph, root privileges, and stable behavior across repeated suspend/resume.

## Integration Points
Installed by the Makefile. It is useful when investigating process activity around repeated suspend/resume rather than device function call detail.

## Risks
The header comment references `config/suspend-proc.cfg`, which does not match this file name. Back-to-back suspend can expose platform instability and makes timing interpretation more complex. Process capture increases trace volume.

## Test/Build Signals
Run on a test machine and verify two cycles are represented, delays appear, process rows are present, and no dev/callgraph sections are generated.
