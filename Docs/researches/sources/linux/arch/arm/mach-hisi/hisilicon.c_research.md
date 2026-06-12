# Research: sources/linux/arch/arm/mach-hisi/hisilicon.c

## Purpose
- This file is the top-level Device Tree machine registration point for HiSilicon ARM support.
- It usually defines compatibility strings and ties them to the arch-level callbacks that the ARM machine framework invokes during early boot.

## Important APIs/Data Structures
- Key functions include `hi3620_map_io`.
- Important local data definitions include `map_desc`, `HI3620_SYSCTRL_PHYS_BASE`, `HI3620_SYSCTRL_VIRT_BASE`.

## Control Flow
- The file culminates in `DT_MACHINE_START(HI3620, "Hisilicon Hi3620 (Flattened Device Tree)")`, which registers the machine hooks that the ARM core invokes during boot.
- The runtime flow centers on `hi3620_map_io` and the registration or callback sites that invoke it from the machine framework.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/clocksource.h>, <linux/irqchip.h>, <asm/mach/arch.h>, <asm/mach/map.h>.
- It relies on HiSilicon-specific sysctrl mappings, SMP helpers from `core.h`, and DT-provided compatible nodes for register discovery.

## Integration Points
- Its main integration point is the ARM machine descriptor table, which ties these callbacks into the architecture boot path for matching Device Tree compatibles.

## Risks
- The code directly programs MMIO or port-mapped registers, so ordering mistakes, bad offsets, or wrong compatible matches can cause early-boot failures that are difficult to diagnose.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a HiSilicon ARM machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
