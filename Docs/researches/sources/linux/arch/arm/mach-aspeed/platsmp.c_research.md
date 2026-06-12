# Research: sources/linux/arch/arm/mach-aspeed/platsmp.c

## Purpose
- Implements SoC-specific SMP preparation and secondary-core boot logic for ARM multiprocessor bring-up.

## Important APIs/Data Structures
- Key C entry points include aspeed_g6_boot_secondary, aspeed_g6_smp_prepare_cpus, __initconst.
- Compatibility matching is driven by device-tree strings such as secboot_node = of_find_compatible_node(NULL, NULL, "aspeed,ast2600-smpmem");; CPU_METHOD_OF_DECLARE(aspeed_smp, "aspeed,ast2600-smp", &aspeed_smp_ops);.

## Control Flow
- The file prepares any boot-address or power-control registers needed for secondaries, then exposes an `smp_operations` table whose callbacks the generic ARM SMP layer invokes during bring-up.

## Dependencies
- Direct dependencies include linux/of_address.h, linux/io.h, linux/of.h, linux/smp.h.

## Integration Points
- Integrates with the generic ARM SMP layer through `CPU_METHOD_OF_DECLARE` or machine-descriptor `.smp` hooks and with DT CPU nodes that describe secondary boot resources.

## Risks
- Secondary-CPU startup code is highly timing- and register-sensitive; wrong boot vectors, power sequencing, or SCU assumptions typically fail as silent SMP bring-up hangs.

## Test/Build Signals
- SMP build signals include the `struct smp_operations` table and any `CPU_METHOD_OF_DECLARE` or `.smp = smp_ops(...)` registration in the file.
