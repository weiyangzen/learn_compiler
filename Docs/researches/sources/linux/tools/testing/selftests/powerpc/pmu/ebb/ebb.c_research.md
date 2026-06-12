# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/ebb.c

## Purpose
Implements shared EBB PMU test support: handler setup, state accounting, counter reads/writes, event initialization, enable/disable helpers, support detection, and child-process coordination.

## Important APIs/Data Structures
Defines global `ebb_state`, `sample_period`, `ebb_hook()`, `reset_ebb*()`, `ebb_check_mmcr0()`, `ebb_check_count()`, `standard_ebb_callee()`, `setup_ebb_handler()`, state dump/clear helpers, `count_pmc()`, `ebb_event_enable()`, `ebb_freeze_pmcs()`, `ebb_unfreeze_pmcs()`, `ebb_global_enable()`, `ebb_global_disable()`, `ebb_is_supported()`, event init helpers, `ebb_child()`, `catch_sigill()`, and PMC write helpers.

## Control Flow
Tests initialize events, call setup to install `ebb_handler` in `SPRN_EBBHR`, enable global/event PMU state, run workloads, let the assembly handler call `ebb_hook()`/callee, and then inspect `ebb_state` and hardware SPRs.

## Dependencies
Uses PMU/event/trace helpers, signal/setjmp/sched/wait/ioctl libc APIs, PowerPC SPR access macros from `reg.h`, and the assembly `ebb_handler.S` entry.

## Integration Points
This is the central implementation backing nearly every EBB test in the listed subset.

## Risks
EBB state reset is hardware-ordering-sensitive. Incorrect SPR masks, handler entry address handling across ELF ABIs, or stale global state can cause cascading failures across tests.

## Test/Build Signals
Build/link success for all EBB binaries and runtime handler counts/counter ranges matching expectations validate this support layer.
