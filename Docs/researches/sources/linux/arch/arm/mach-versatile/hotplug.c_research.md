# Research: sources/linux/arch/arm/mach-versatile/hotplug.c

## Purpose
- Implements the CPU hotplug kill/die side of the platform SMP contract.
- The main implementation entry points in this file are `versatile_immitation_enter_lowpower, versatile_immitation_leave_lowpower, versatile_immitation_do_lowpower, versatile_immitation_cpu_die`, which anchor the machine-specific boot or power-management sequence.

## Important APIs/Data Structures
- Key C-visible routines are `versatile_immitation_enter_lowpower, versatile_immitation_leave_lowpower, versatile_immitation_do_lowpower, versatile_immitation_cpu_die`.

## Control Flow
- The implementation is organized around `versatile_immitation_enter_lowpower` and then fans out into `versatile_immitation_leave_lowpower, versatile_immitation_do_lowpower, versatile_immitation_cpu_die` as initialization or state transitions continue.

## Dependencies
- Direct header dependencies include `linux/kernel.h, linux/errno.h, linux/smp.h, asm/smp_plat.h, asm/cp15.h, platsmp.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `platsmp.h`.

## Integration Points
- It also shares state or declarations with sibling files through `platsmp.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_warn("CPU%u: %u spurious wakeup calls\n", cpu, spurious);` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
