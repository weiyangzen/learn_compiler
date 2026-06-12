# Research: sources/linux/arch/arm/mach-spear/hotplug.c

## Purpose
This file implements SPEAr13xx CPU hotplug shutdown and wake handling. It is the low-level path that takes a CPU out of the coherent domain, parks it in `wfi`, and restores coherency when it is properly released again.

## Important APIs/Data Structures
The core API is `spear13xx_cpu_die(unsigned int cpu)`. Supporting helpers `cpu_enter_lowpower()`, `cpu_leave_lowpower()`, and `spear13xx_do_lowpower()` encapsulate CP15 cache/coherency manipulation and the `wfi` loop with spurious wakeup accounting.

## Control Flow
Offlining a CPU enters low-power mode by disabling coherency and data cache participation, then loops in `wfi()` until `spear_pen_release` equals the CPU ID. After a legitimate release it restores coherency and cache state, then logs if any spurious wakeups occurred while waiting.

## Dependencies
It depends on the shared `spear_pen_release` protocol from `platsmp.c`, ARM CP15 semantics, and generic ARM SMP/hotplug infrastructure. The Makefile forces ARMv7 code generation for this file because of the instructions used.

## Integration Points
This file plugs into `spear13xx_smp_ops` in `platsmp.c` as the `.cpu_die` method. It is the hotplug counterpart to the secondary holding-pen startup logic in `headsmp.S`.

## Risks
This is low-level hotplug code manipulating coherency directly, so bugs can corrupt cache state or strand CPUs indefinitely. The spurious wakeup loop is also a reminder that wake events may happen outside intended control flow.

## Test/Build Signals
Build signals are successful ARMv7 assembly generation and linkage with the SMP backend. Runtime validation is repeated CPU offline/online on SPEAr13xx without hangs or persistent spurious-wakeup warnings.
