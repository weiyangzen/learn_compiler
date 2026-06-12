# Research: sources/linux/arch/arm/mach-keystone/keystone.c

## Purpose
- This file is the top-level Device Tree machine registration point for TI Keystone support.
- It usually defines compatibility strings and ties them to the arch-level callbacks that the ARM machine framework invokes during early boot.

## Important APIs/Data Structures
- Key functions include `keystone_pm_runtime_init`, `keystone_platform_notifier`, `keystone_init`, `keystone_pv_fixup`.
- Important local data definitions include `dev_pm_domain`, `pm_clk_notifier_block`, `of_device_id`, `device_node`, `notifier_block`, `device`, `KEYSTONE_LOW_PHYS_START`, `KEYSTONE_LOW_PHYS_SIZE`, `KEYSTONE_LOW_PHYS_END`, `KEYSTONE_HIGH_PHYS_START`.

## Control Flow
- The file culminates in `DT_MACHINE_START(KEYSTONE, "Keystone")`, which registers the machine hooks that the ARM core invokes during boot.
- The runtime path is organized around helpers such as `keystone_pm_runtime_init`, `keystone_platform_notifier`, and `keystone_init`, which sequence register setup and then hand off to generic kernel infrastructure.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/io.h>, <linux/dma-map-ops.h>, <linux/init.h>, <linux/pm_runtime.h>, <linux/pm_clock.h>, <linux/memblock.h>, <linux/of.h>, <linux/platform_device.h>.
- It is coupled to the rest of the `mach-keystone` directory through local headers, exported symbols, and machine-specific Kconfig/Makefile selections.

## Integration Points
- Its main integration point is the ARM machine descriptor table, which ties these callbacks into the architecture boot path for matching Device Tree compatibles.

## Risks
- This file participates in low-level TI Keystone platform setup, so regressions tend to appear early and can affect the whole machine rather than one driver.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a TI Keystone machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
