# Research: sources/linux/arch/arm/kernel/smp_scu.c

## Purpose
This file manages ARM Snoop Control Unit (SCU) discovery, enabling, and CPU power-mode programming for SMP-capable cores that use an SCU.

## Important APIs/data structures
- `scu_get_core_count(void __iomem *scu_base)`.
- `scu_enable(void __iomem *scu_base)`.
- `scu_power_mode(void __iomem *scu_base, unsigned int mode)`.
- `scu_cpu_power_enable(void __iomem *scu_base, unsigned int cpu)`.
- `scu_get_cpu_power_mode(void __iomem *scu_base, unsigned int logical_cpu)`.
- Internal helper `scu_set_power_mode_internal()`.

## Control flow
`scu_get_core_count()` reads `SCU_CONFIG` and returns the encoded core count plus one. `scu_enable()` optionally applies the Cortex-A9 erratum 764369 workaround, checks whether the SCU is already enabled, sets enable and possibly standby bits, writes the control register, and flushes caches so pre-SCU data becomes visible to other CPUs.

Power-mode helpers map a logical CPU to MPIDR affinity level 0, validate mode/cpu ranges, then update or read the `SCU_CPU_STATUS` field. The public `scu_power_mode()` operates on the current CPU and must be called with preemption/interrupt constraints already satisfied.

## Dependencies
- MMIO access from `<linux/io.h>`.
- CPU identification and logical-map helpers from `<asm/cputype.h>` and `<asm/smp_plat.h>`.
- Cache maintenance from `<asm/cacheflush.h>`.

## Integration points
- Typically used by platform SMP bring-up and low-power paths.
- Complements `smp.c` by enabling coherency hardware before secondaries run.

## Risks
- Disabling coherency or misprogramming power modes at the wrong time can corrupt shared memory behavior.
- Erratum handling is CPU-model-specific.

## Test/build signals
- Runtime validation includes correct secondary CPU coherency and low-power transitions on SCU-based systems.
- `CONFIG_SMP` controls whether the core-count and enable helpers are emitted.
