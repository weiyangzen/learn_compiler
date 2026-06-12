# Research: sources/linux/arch/arm/mach-imx/platsmp.c

## Purpose
- This file implements SMP bring-up or CPU hotplug handling for Freescale/NXP i.MX hardware.
- It is responsible for secondary CPU boot vectors, reset sequencing, coherency state, and the hand-off between firmware-visible registers and Linux SMP operations.

## Important APIs/Data Structures
- Key functions include `imx_scu_map_io`, `imx_boot_secondary`, `imx_smp_init_cpus`, `imx_smp_prepare`, `imx_smp_prepare_cpus`, `imx7_smp_init_cpus`, `ls1021a_boot_secondary`, `ls1021a_smp_prepare_cpus`.
- Important local data definitions include `map_desc`, `task_struct`, `smp_operations`, `device_node`, `DCFG_CCSR_SCRATCHRW1`.

## Control Flow
- The runtime path is organized around helpers such as `imx_scu_map_io`, `imx_boot_secondary`, and `imx_smp_init_cpus`, which sequence register setup and then hand off to generic kernel infrastructure.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/init.h>, <linux/of_address.h>, <linux/of.h>, <linux/smp.h>, <asm/cacheflush.h>, <asm/page.h>, <asm/smp_scu.h>, <asm/mach/map.h>.
- It also depends on sibling i.MX helpers declared in local headers like `common.h`, `hardware.h`, or interrupt/PM support files selected by the machine Makefile.

## Integration Points
- Integration is mostly through callback registration structures and direct calls from neighboring machine files rather than through user-facing driver APIs.

## Risks
- The code directly programs MMIO or port-mapped registers, so ordering mistakes, bad offsets, or wrong compatible matches can cause early-boot failures that are difficult to diagnose.
- This path touches CPU power, suspend, or secondary-core control; mistakes can manifest as hangs, lost wakeups, or CPUs that never come back online.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a Freescale/NXP i.MX machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
