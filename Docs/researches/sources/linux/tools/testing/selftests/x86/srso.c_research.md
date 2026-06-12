# Research: sources/linux/tools/testing/selftests/x86/srso.c

## Purpose
Checks whether speculative return-stack-overflow mitigation state can be inferred through perf branch sampling behavior.

## Important APIs/Data Structures
Contains a `main()` that uses `perf_event_open`, `linux/perf_event.h` branch-sampling configuration, CPUID helpers, and ioctl/syscall error handling.

## Control Flow
The test probes CPU capability/mitigation preconditions, opens a perf event configured for branch sampling, enables/disables it around a workload, and reports pass/skip/fail depending on kernel support and observed setup success.

## Dependencies
Depends on perf events, CPUID feature discovery, `ioctl`, raw syscalls, errno values, and kernel permissions for performance monitoring.

## Integration Points
Connects x86 speculation-mitigation selftests with perf event branch-stack exposure.

## Risks
May skip or fail under restrictive perf paranoid settings, unsupported CPUs, virtualized environments, or kernels without the relevant mitigation/event support.

## Test/Build Signals
Build is a normal C selftest build; runtime pass/skip depends on perf event availability and expected mitigation-related behavior.
