# Research: sources/linux/tools/perf/pmu-events/arch/common/common/software.json

## Purpose
This file defines 15 common software event aliases for perf. These events represent kernel-maintained counts or clocks rather than hardware PMU counters, including CPU time, task time, page faults, context switches, migrations, alignment/emulation faults, dummy events, BPF output, and cgroup switches.

## Important APIs/data structures
Each entry uses `EventName`, `ConfigCode`, `BriefDescription`, `Unit`, and sometimes `ScaleUnit`. The `Unit` is `software`, binding these aliases to the software perf event type. Names include `cpu-clock`, `task-clock`, `faults`, `page-faults`, `context-switches`, `cs`, `cpu-migrations`, `migrations`, `minor-faults`, `major-faults`, `alignment-faults`, `emulation-faults`, `dummy`, `bpf-output`, and `cgroup-switches`.

## Control flow
Perf's common event generation path emits these aliases as software-unit events. At runtime, perf resolves them to software event config codes and asks the kernel perf subsystem to count scheduler, fault, clock, BPF, or cgroup activity.

## Dependencies
The file depends on Linux perf software event config codes and on perf's `software` unit handling. It is common across architectures because the kernel provides these events independently of CPU PMU hardware.

## Integration points
These aliases feed common metrics such as CPU utilization, context-switch rate, migration rate, and page-fault rate. They also provide building blocks for profiling sessions where hardware counters are unavailable or need to be correlated with scheduler/kernel activity.

## Risks
Software events can have different overhead and semantics from hardware PMU events. Some aliases, such as `bpf-output` or `cgroup-switches`, require kernel support and may not behave uniformly across kernel versions or permissions.

## Test/build signals
Signals include valid JSON, generated aliases under the `software` unit, and `perf list software` visibility. Runtime checks include `perf stat -e task-clock,context-switches,page-faults` and verifying that aliases like `cs` resolve to the same software event as their long forms.
