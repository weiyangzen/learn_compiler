# Research: sources/linux/arch/arm/mach-imx/mach-imx27.c

## Purpose
- This file is a machine descriptor and platform-initialization unit for a Freescale/NXP i.MX SoC or board variant.
- It typically binds device-tree compatibility strings to init hooks that set up IRQs, clocks, PM helpers, cpuidle, SMP, or board quirks during boot.

## Important APIs/Data Structures
- Key functions include `mx27_map_io`, `imx27_init_early`.
- Important local data definitions include `map_desc`.

## Control Flow
- The file culminates in `DT_MACHINE_START(IMX27_DT, "Freescale i.MX27 (Device Tree Support)")`, which registers the machine hooks that the ARM core invokes during boot.
- The runtime flow centers on `mx27_map_io` and the registration or callback sites that invoke it from the machine framework.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/init.h>, <asm/mach/arch.h>, <asm/mach/map.h>, "common.h", "hardware.h", "mx27.h".
- It also depends on sibling i.MX helpers declared in local headers like `common.h`, `hardware.h`, or interrupt/PM support files selected by the machine Makefile.

## Integration Points
- Its main integration point is the ARM machine descriptor table, which ties these callbacks into the architecture boot path for matching Device Tree compatibles.

## Risks
- This file participates in low-level Freescale/NXP i.MX platform setup, so regressions tend to appear early and can affect the whole machine rather than one driver.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a Freescale/NXP i.MX machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
