# Research: sources/linux/include/linux/sched/isolation.h

## Purpose
Defines housekeeping CPU categories and APIs for CPU isolation, nohz/full, managed IRQ isolation, and scheduler-domain isolation.

## Important APIs/Data Structures
Defines `enum hk_type`, `housekeeping_overridden`, `housekeeping_any_cpu()`, `housekeeping_cpumask()`, `housekeeping_enabled()`, `housekeeping_affine()`, `housekeeping_test_cpu()`, `housekeeping_update()`, `housekeeping_init()`, `housekeeping_cpu()`, and `cpu_is_isolated()`.

## Control Flow
When CPU isolation is enabled, callers query or apply housekeeping masks per type. `housekeeping_cpu()` fast-paths to true unless the static key says housekeeping is overridden. Without isolation, helpers return current CPU, possible CPU mask, true test results, or no-op behavior.

## Dependencies
Includes cpumask, init, and tick headers; depends on `CONFIG_CPU_ISOLATION`, static keys, boot-time isolation/nohz arguments, and task affinity support.

## Integration Points
Scheduler domains, workqueues, timers, RCU, ticks, managed IRQs, and kthreads use housekeeping masks to keep background work off isolated CPUs.

## Risks
Confusing `HK_TYPE_DOMAIN_BOOT`, `HK_TYPE_DOMAIN`, and `HK_TYPE_KERNEL_NOISE` can place work on CPUs intended to be isolated. Disabled builds return permissive defaults, which can hide isolation assumptions.

## Test/Build Signals
Build with CPU isolation on/off. Runtime signals include boot parameter parsing, housekeeping mask verification, cpuset isolated partition updates, and nohz_full workload isolation tests.
