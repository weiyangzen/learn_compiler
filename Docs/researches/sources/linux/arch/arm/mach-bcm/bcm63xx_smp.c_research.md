# Research: sources/linux/arch/arm/mach-bcm/bcm63xx_smp.c

## Purpose
- Implements SoC-specific SMP preparation and secondary-core boot logic for ARM multiprocessor bring-up.

## Important APIs/Data Structures
- Key C entry points include scu_a9_enable, bcm63138_smp_prepare_cpus, __initconst.
- Important file-local types include struct task_struct, struct device_node.
- Compatibility matching is driven by device-tree strings such as { .compatible = "brcm,bcm63138-bootlut", }; CPU_METHOD_OF_DECLARE(bcm63138_smp, "brcm,bcm63138", &bcm63138_smp_ops);.

## Control Flow
- The file prepares any boot-address or power-control registers needed for secondaries, then exposes an `smp_operations` table whose callbacks the generic ARM SMP layer invokes during bring-up.

## Dependencies
- Direct dependencies include linux/delay.h, linux/init.h, linux/smp.h, linux/io.h, linux/of.h, linux/of_address.h, asm/cacheflush.h, asm/smp_scu.h, asm/smp_plat.h, asm/vfp.h, bcm63xx_smp.h.
- Depends on SCU helpers from `asm/smp_scu.h`, CPU DT lookup, the Broadcom PMB power-on routine in `bcm63xx_pmb.c`, and VFP policy code.

## Integration Points
- Integrates with the generic ARM SMP layer through `CPU_METHOD_OF_DECLARE` or machine-descriptor `.smp` hooks and with DT CPU nodes that describe secondary boot resources.

## Risks
- Secondary-CPU startup code is highly timing- and register-sensitive; wrong boot vectors, power sequencing, or SCU assumptions typically fail as silent SMP bring-up hangs.

## Test/Build Signals
- Compile-time behavior depends on symbols such as CONFIG_VFP, CONFIG_KERNEL_MODE_NEON.
- SMP build signals include the `struct smp_operations` table and any `CPU_METHOD_OF_DECLARE` or `.smp = smp_ops(...)` registration in the file.
