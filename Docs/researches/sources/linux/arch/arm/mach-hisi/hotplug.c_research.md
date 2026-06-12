# Research: sources/linux/arch/arm/mach-hisi/hotplug.c

## Purpose
- This file implements SMP bring-up or CPU hotplug handling for HiSilicon ARM hardware.
- It is responsible for secondary CPU boot vectors, reset sequencing, coherency state, and the hand-off between firmware-visible registers and Linux SMP operations.

## Important APIs/Data Structures
- Key functions include `set_cpu_hi3620`, `hi3xxx_hotplug_init`, `hi3xxx_set_cpu`, `hix5hd2_hotplug_init`, `hix5hd2_set_cpu`, `hip01_set_cpu`, `cpu_enter_lowpower`, `hi3xxx_cpu_die`.
- Important local data definitions include `device_node`, `SCISOEN`, `SCISODIS`, `SCPERPWREN`, `SCPERPWRDIS`, `SCCPUCOREEN`, `SCCPUCOREDIS`, `SCPERCTRL0`, `SCCPURSTEN`, `SCCPURSTDIS`.

## Control Flow
- The runtime path is organized around helpers such as `set_cpu_hi3620`, `hi3xxx_hotplug_init`, and `hi3xxx_set_cpu`, which sequence register setup and then hand off to generic kernel infrastructure.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/cpu.h>, <linux/delay.h>, <linux/io.h>, <linux/of_address.h>, <asm/cacheflush.h>, <asm/smp_plat.h>, "core.h".
- It relies on HiSilicon-specific sysctrl mappings, SMP helpers from `core.h`, and DT-provided compatible nodes for register discovery.

## Integration Points
- Integration is mostly through callback registration structures and direct calls from neighboring machine files rather than through user-facing driver APIs.

## Risks
- The code directly programs MMIO or port-mapped registers, so ordering mistakes, bad offsets, or wrong compatible matches can cause early-boot failures that are difficult to diagnose.
- This path touches CPU power, suspend, or secondary-core control; mistakes can manifest as hangs, lost wakeups, or CPUs that never come back online.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a HiSilicon ARM machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
