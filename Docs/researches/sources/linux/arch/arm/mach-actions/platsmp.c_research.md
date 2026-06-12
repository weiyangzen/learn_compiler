# Research: sources/linux/arch/arm/mach-actions/platsmp.c

## Purpose
- Implements SoC-specific SMP preparation and secondary-core boot logic for ARM multiprocessor bring-up.

## Important APIs/Data Structures
- Key C entry points include s500_wakeup_secondary, s500_smp_boot_secondary, s500_smp_prepare_cpus, __initconst.
- Important file-local types include struct device_node.
- Compatibility matching is driven by device-tree strings such as node = of_find_compatible_node(NULL, NULL, "actions,s500-timer");; node = of_find_compatible_node(NULL, NULL, "actions,s500-sps");; node = of_find_compatible_node(NULL, NULL, "arm,cortex-a9-scu");; CPU_METHOD_OF_DECLARE(s500_smp, "actions,s500-smp", &s500_smp_ops);.

## Control Flow
- The file prepares any boot-address or power-control registers needed for secondaries, then exposes an `smp_operations` table whose callbacks the generic ARM SMP layer invokes during bring-up.

## Dependencies
- Direct dependencies include linux/delay.h, linux/io.h, linux/of.h, linux/of_address.h, linux/smp.h, linux/soc/actions/owl-sps.h, asm/cacheflush.h, asm/smp_plat.h, asm/smp_scu.h, trace/events/ipi.h.

## Integration Points
- Integrates with the generic ARM SMP layer through `CPU_METHOD_OF_DECLARE` or machine-descriptor `.smp` hooks and with DT CPU nodes that describe secondary boot resources.

## Risks
- Secondary-CPU startup code is highly timing- and register-sensitive; wrong boot vectors, power sequencing, or SCU assumptions typically fail as silent SMP bring-up hangs.

## Test/Build Signals
- SMP build signals include the `struct smp_operations` table and any `CPU_METHOD_OF_DECLARE` or `.smp = smp_ops(...)` registration in the file.
