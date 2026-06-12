# Research: sources/linux/arch/arm/mach-hisi/platsmp.c

## Purpose
- This file implements SMP bring-up or CPU hotplug handling for HiSilicon ARM hardware.
- It is responsible for secondary CPU boot vectors, reset sequencing, coherency state, and the hand-off between firmware-visible registers and Linux SMP operations.

## Important APIs/Data Structures
- Key functions include `hi3xxx_set_cpu_jump`, `hi3xxx_get_cpu_jump`, `hisi_enable_scu_a9`, `hi3xxx_smp_prepare_cpus`, `hi3xxx_boot_secondary`, `hisi_common_smp_prepare_cpus`, `hix5hd2_set_scu_boot_addr`, `hix5hd2_boot_secondary`.
- Important local data definitions include `device_node`, `task_struct`, `smp_operations`, `HIX5HD2_BOOT_ADDRESS`, `SC_SCTL_REMAP_CLR`, `HIP01_BOOT_ADDRESS`, `REG_SC_CTRL`.

## Control Flow
- It publishes SMP operations through `CPU_METHOD_OF_DECLARE(hi3xxx_smp, "hisilicon,hi3620-smp", ...)`, letting the generic CPU-method parser select the file's boot logic from DT.
- The runtime path is organized around helpers such as `hi3xxx_set_cpu_jump`, `hi3xxx_get_cpu_jump`, and `hisi_enable_scu_a9`, which sequence register setup and then hand off to generic kernel infrastructure.
- Most operations are one-way hardware bring-up or state transitions rather than reusable library-style calls, so ordering is an important part of the design.

## Dependencies
- The file depends on kernel and ARM headers such as <linux/smp.h>, <linux/io.h>, <linux/of_address.h>, <linux/delay.h>, <asm/cacheflush.h>, <asm/smp_plat.h>, <asm/smp_scu.h>, <asm/mach/map.h>.
- It relies on HiSilicon-specific sysctrl mappings, SMP helpers from `core.h`, and DT-provided compatible nodes for register discovery.

## Integration Points
- The generic SMP bring-up code integrates through the published `struct smp_operations` selected by the OF CPU-method binding.

## Risks
- The code directly programs MMIO or port-mapped registers, so ordering mistakes, bad offsets, or wrong compatible matches can cause early-boot failures that are difficult to diagnose.
- This path touches CPU power, suspend, or secondary-core control; mistakes can manifest as hangs, lost wakeups, or CPUs that never come back online.
- Most logic here is board- or SoC-specific and validated on real hardware, so behavior can be hard to confirm in generic build-only environments.

## Test/Build Signals
- Runtime validation for this file usually comes from booting a HiSilicon ARM machine path and exercising the initialization hook or exported helper it defines.
- Common failure modes are early boot hangs, missing device registration, incorrect interrupt routing, or suspend/SMP regressions rather than unit-test failures.
