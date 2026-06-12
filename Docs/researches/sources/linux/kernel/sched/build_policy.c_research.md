# Research: sources/linux/kernel/sched/build_policy.c

## Purpose
`build_policy.c` is an aggregate scheduler compilation unit for policy-related scheduler code. It coalesces many smaller source files into one unit to reduce repeated header processing while keeping the unit roughly balanced with other large scheduler objects.

## Important APIs and Data Structures
- It directly includes scheduler and kernel headers needed by policy modules, such as clock, cputime, hotplug, isolation, POSIX timers, RT, cpuidle, PM, PSI, rhashtable, seq buffers, slab, suspend, and UAPI scheduling types.
- Internal scheduler headers include `sched.h`, `smp.h`, `autogroup.h`, `stats.h`, and `pelt.h`.
- Included source modules are `idle.c`, `rt.c`, `cpudeadline.c`, `pelt.c`, `cputime.c`, `deadline.c`, optional scheduler-ext files, and `syscalls.c`.

## Control Flow
There is no runtime control flow in this wrapper itself. During compilation, the preprocessor builds one translation unit by first loading shared headers, then including policy implementation `.c` files in a fixed order. If `CONFIG_SCHED_CLASS_EXT` is enabled, the scheduler extension internal header and source files are included before scheduler syscalls.

## Dependencies
This file depends on all included source files being compatible in a single translation unit and on include ordering preventing missing declarations or duplicate symbols. It also depends on `CONFIG_SCHED_CLASS_EXT` for optional extension scheduler code.

## Integration Points
The scheduler Makefile builds this file as `build_policy.o`. Its included sources provide idle, RT, deadline, PELT, cputime, scheduler extension, and syscall-facing policy behavior to the final kernel image.

## Risks
Because it includes `.c` files directly, static symbols share one translation-unit namespace and include-order changes can create conflicts or hidden dependencies. Adding headers or source files here can affect compile time and instrumentation settings for the whole policy unit. Optional scheduler extension includes must remain ordered with their internal definitions.

## Test and Build Signals
The key signal is successful compilation of `build_policy.o` across scheduler config combinations, especially with and without `CONFIG_SCHED_CLASS_EXT`. Runtime testing belongs to the included modules; this wrapper's regressions usually surface as compile errors, duplicate definitions, missing declarations, or changed object instrumentation.
