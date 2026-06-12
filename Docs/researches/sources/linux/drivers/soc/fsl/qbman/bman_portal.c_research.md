# Research: sources/linux/drivers/soc/fsl/qbman/bman_portal.c

## Purpose
Probes DPAA1 BMan portal platform devices, maps portal regions, assigns portals to CPUs, initializes affine portals, and handles CPU hotplug IRQ affinity.

## Important APIs/Data Structures
Tracks `affine_bportals[NR_CPUS]`, `portal_cpus`, `__bman_portals_probed`, and `bman_lock`. `struct bm_portal_config` instances carry CE/CI mappings, CPU, IRQ, and device pointer into `bman_create_affine_portal()`.

## Control Flow
Probe waits for global BMan CCSR initialization, maps CE via `memremap()` and CI via `ioremap()`, picks the first unassigned CPU, initializes the portal, adjusts IRQ affinity if the CPU is offline, and performs stale pool cleanup when needed. CPU hotplug callbacks redirect portal IRQ affinity away from offline CPUs and back on online.

## Dependencies
Depends on `bman_is_probed()`, `bman_create_affine_portal()`, `bman_p_irqsource_add()`, `bm_shutdown_pool()`, DPAA portal resource indices, and CPU hotplug APIs.

## Integration Points
Registers a platform driver for `fsl,bman-portal`. Created portals back the per-CPU BMan API in `bman.c`.

## Risks
More portal devices than CPUs are skipped after marking portals probed. Mapping or portal init failure sets global portal-probe failure. Cleanup drains all pools and can fail if shutdown times out.

## Test/Build Signals
Probe should log `Portal initialised, cpu N`. CPU hotplug tests should show IRQ affinity changes without losing BMan API functionality.
