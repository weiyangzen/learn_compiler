# Research: sources/linux/arch/arm/mach-imx/cpu-imx27.c

## Purpose
- This file provides CPU or SoC-identification helpers for the Freescale/NXP i.MX machine code.
- Its responsibilities usually include silicon revision discovery, AIPS or reset setup, and family-specific helper routines used by board descriptors and PM code.

## Important APIs/Data Structures
- Key functions include `mx27_read_cpu_rev`, `mx27_revision`.
- Important local data definitions include `device_node`, `SYS_CHIP_ID`, `SYSCTRL_OFFSET`.
- Symbols exported to other machine code include `mx27_revision`.

## Control Flow
- The runtime flow centers on `mx27_read_cpu_rev` and the registration or callback sites that invoke it from the machine framework.
- Static registration hooks include `EXPORT_SYMBOL(mx27_revision)`, which place the code on early-boot, arch-init, or subsystem-init execution paths.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/io.h>, <linux/of_address.h>, <linux/module.h>, "hardware.h".
- It also depends on sibling i.MX helpers declared in local headers like `common.h`, `hardware.h`, or interrupt/PM support files selected by the machine Makefile.

## Integration Points
- Other machine files integrate with it through exported helpers like `mx27_revision`.
- Kernel initcall registration is another explicit integration point because it controls when the file's setup runs relative to the rest of the platform.

## Risks
- The code directly programs MMIO or port-mapped registers, so ordering mistakes, bad offsets, or wrong compatible matches can cause early-boot failures that are difficult to diagnose.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a Freescale/NXP i.MX machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
