# Research: sources/linux/tools/power/pm-graph/config/suspend.cfg

## Purpose
This is the generic sleepgraph profile for an S3 suspend-to-memory test with standard timeline output.

## Important APIs/Data Structures
Settings include `mode: mem`, output directory `suspend-{hostname}-{date}-{time}`, `rtcwake: 15`, `addlogs: false`, `proc: false`, `dev: false`, `x2: false`, `mindev: 0.001`, `callgraph: false`, `mincg: 1`, and `timeprec: 3`.

## Control Flow
Sleepgraph reads the configuration, executes one mem suspend/resume cycle with automatic RTC wakeup, and produces the baseline HTML timeline without dev or callgraph instrumentation.

## Dependencies
It depends on mem suspend support, rtcwake, root privileges, and normal sleepgraph log capture/rendering.

## Integration Points
Installed by the Makefile as the primary pm-graph suspend profile. It is the baseline for comparison with `suspend-dev.cfg`, `suspend-callgraph.cfg`, and `suspend-x2-proc.cfg`.

## Risks
Minimal instrumentation keeps output small but may not explain latency sources. `addlogs: false` omits raw logs from HTML, requiring separate files for deeper analysis.

## Test/Build Signals
Run `sleepgraph.py -config config/suspend.cfg`; verify suspend/resume, output directory naming, HTML generation, and lack of dev/callgraph/process overlays.
