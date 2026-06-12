# Research: sources/linux/include/linux/profile.h

## Purpose
Declares the legacy kernel profiling interface for CPU, scheduler, and KVM profiling hooks.

## Important APIs/Data Structures
Defines `CPU_PROFILING`, `SCHED_PROFILING`, and `KVM_PROFILING`, plus `prof_on`. APIs include `create_proc_profile()`, `profile_init()`, `profile_setup()`, `profile_tick()`, `setup_profiling_timer()`, `profile_hits()`, and inline `profile_hit()`.

## Control Flow
`profile_hit()` is optimized for the common disabled case: it calls `profile_hits()` only when `prof_on == type`. If profiling is disabled, all profile operations compile to stubs and `prof_on` is defined as `0`.

## Dependencies
Includes kernel, init, cache, and errno headers; optionally depends on procfs for `/proc/profile`.

## Integration Points
Timer ticks, scheduler/KVM hooks, and procfs profiling output use this interface when `CONFIG_PROFILING` is enabled.

## Risks
Profiling code must stay cheap when disabled. Type mismatches in `prof_on` checks or high-frequency calls can distort system performance.

## Test/Build Signals
Build combinations for `CONFIG_PROFILING` and `CONFIG_PROC_FS`; boot parameter parsing for `profile_setup()` and `/proc/profile` creation are useful runtime signals.
