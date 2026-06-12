# Research: sources/linux/arch/mips/kernel/smp-cps.c

## Purpose
- Implements SMP support for MIPS Coherent Processing System platforms using CM/CPC/GIC infrastructure.
- Handles topology discovery, exception-vector allocation, core/VPE boot, coherency setup, and hotplug/power-down.

## Important APIs/Data Structures
- `mips_cps_cluster_bootcfg` and its nested cluster/core/VPE boot config objects track per-cluster bring-up state.
- `cps_smp_setup()`, `cps_prepare_cpus()`, `cps_boot_secondary()`, `cps_init_secondary()`, and `cps_smp_finish()` form the main SMP path.
- `allocate_cps_vecs()` and `setup_cps_vecs()` allocate and populate BEV exception vectors for remote cores.
- `register_cps_smp_ops()` installs the `cps_smp_ops` table after CM/GIC capability checks.

## Control Flow
- Early setup discovers cluster/core/VPE topology, marks possible CPUs, initializes core 0 coherency, and allocates boot vectors.
- Preparation validates coherent cache attributes, optionally limits usable cores, builds vector memory, and allocates boot configuration structures.
- `cps_boot_secondary()` either powers up a cold core with `boot_core()` or asks an online sibling to boot another VPE.
- Secondary CPUs disable unwanted MT state, validate VP identity, configure interrupts, synchronize timers in generic SMP code, and then go online.
- Hotplug paths choose halt versus power-gate behavior and `cps_cleanup_dead_cpu()` waits for the hardware state transition to complete.

## Dependencies
- Depends on CM/CPC/GCR/GIC register APIs, memblock allocation, MIPS MT helpers, cache helpers, and generic SMP/hotplug infrastructure.
- Uses uasm-generated boot stubs and copied exception handlers from the trap subsystem.

## Integration Points
- Installs itself into generic SMP flow through `register_smp_ops(&cps_smp_ops)`.
- Shares delay calibration with generic code via `calibrate_delay_is_known()`.
- Coordinates with power-management code through `cps_pm_*` helpers and with trap setup through generated BEV vectors.

## Risks
- This file couples software state tightly to CM/CPC sequencing; failures in vector placement, coherency configuration, or power sequencing can leave remote cores unrecoverable.
- Dynamic restriction to a single core when CCA or dcache aliasing is unsuitable changes platform capacity at boot and may surprise higher layers.
- Hotplug cleanup assumes specific CPC sequence states and can continue after warnings, leaving uncertain hardware state.

## Test/Build Signals
- Build signals are `register_cps_smp_ops()`, the populated `cps_smp_ops`, and memblock/uasm use in early boot code.
- Runtime signals include topology prints, successful secondary startup, working cross-core IPIs, and clean power-gated hotplug cycles.
