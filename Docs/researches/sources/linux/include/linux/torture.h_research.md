# Research: sources/linux/include/linux/torture.h

## Purpose
Declares common infrastructure for in-kernel torture tests, including parameters, logging, CPU hotplug exercisers, randomized delays, task shuffling, stuttering, shutdown, and kthread helpers.

## Important APIs/Data Structures
Macros include `torture_param()`, `TOROUT_*`, `torture_init_error()`, and kthread create/stop wrappers. `struct torture_random_state` backs the lightweight RNG. APIs cover CPU online/offline testing, randomized hrtimer sleeps, task shuffling, shutdown, stutter control, init/cleanup serialization, must-stop checks, kthread lifecycle, preemption scheduling, and optional affinity control.

## Control Flow
Torture modules call init-begin/end, create worker kthreads, optionally exercise CPU hotplug and stutter phases, run randomized delays, report status, observe stop conditions, then cleanup and stop kthreads.

## Dependencies
The header depends on types, cache alignment, spinlocks, threads, cpumasks, seqlocks, lockdep, completions, debugobjects, compiler helpers, and hrtimers.

## Integration Points
RCU torture, lock torture, and similar stress modules share this support layer for consistent logging, lifecycle, CPU hotplug, and scheduling behavior.

## Risks
Some helpers are only available for specific torture configs. CPU hotplug behavior depends on `CONFIG_HOTPLUG_CPU`. Logging macros rely on module globals such as `torture_type` and `verbose`.

## Test/Build Signals
Build RCU and lock torture as built-in and modules. Runtime tests should validate kthread creation/stop, hotplug exercisers, stutter timing, shutdown callbacks, randomized hrtimer sleeps, and affinity helper behavior.
