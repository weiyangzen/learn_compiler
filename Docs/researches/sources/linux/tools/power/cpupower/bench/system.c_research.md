# Research: sources/linux/tools/power/cpupower/bench/system.c

## Purpose

`system.c` contains cpufreq-bench host interaction helpers for timekeeping, governor changes, CPU affinity, scheduler priority, and pre-run user/system setup.

## Important APIs and Data Structures

Public functions include `get_time()`, `set_cpufreq_governor()`, `set_cpu_affinity()`, `set_process_priority()`, `prepare_user()`, and `prepare_system()`. They use `struct config`, libcpupower `cpupower_is_cpu_online()` and `cpufreq_modify_policy_governor()`, CPU sets, and `sched_param`.

## Control Flow

The benchmark calls `prepare_user()` to estimate duration, `prepare_system()` to set affinity and priority, and later `set_cpufreq_governor()` before timing phases. Individual helpers perform one syscall/library action and report warnings or errors.

## Dependencies

It depends on `gettimeofday()`, `sched_setaffinity()`, `sched_setscheduler()`, libcpupower headers, and writable cpufreq policy sysfs.

## Integration Points

This module isolates privileged/system-specific operations from benchmark timing logic.

## Risks

Affinity and scheduler changes may fail without privileges or on unsupported systems, but the benchmark continues after warnings. Governor changes are fatal to the benchmark path.

## Test and Build Signals

Signals include correct microsecond timestamps, CPU online checks, successful governor changes as root, and graceful warning output when affinity or priority cannot be set.
