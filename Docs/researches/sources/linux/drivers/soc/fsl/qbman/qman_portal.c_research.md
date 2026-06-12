# Research: sources/linux/drivers/soc/fsl/qbman/qman_portal.c

## Purpose
This file is the platform driver for QMan software portals. It binds `fsl,qman-portal` device-tree nodes, maps each portal's cache-enabled and cache-inhibited windows, assigns portals to CPUs, configures portal stash destination, creates affine QMan portals, handles CPU hotplug affinity updates, and performs post-kexec frame queue cleanup when required.

## Important APIs/Data Structures
The file exports `qman_dma_portal` and `qman_portals_probed()`. It uses `struct qm_portal_config` from `qman_priv.h` to carry mapped addresses, IRQ, channel, pool mask, CPU, device, and optional PAMU IOMMU domain. Static state includes `portal_cpus`, `__qman_portals_probed`, and `qman_lock`.

## Control Flow
`qman_portal_probe()` first waits for the global QMan CCSR driver via `qman_is_probed()`. It reads CE/CI memory resources, `cell-index`, and IRQ, maps CE with `memremap()` and CI with `ioremap()`, picks the first unassigned CPU, sets DMA mask, and calls `init_pcfg()`. `init_pcfg()` fixes LIODN offset, configures PAMU/stash destination, creates the affine portal through `qman_create_affine_portal()`, enables configured portal IRQ sources, initializes all CGRs once all possible CPUs have portals, and selects the first portal as `qman_dma_portal`.

## Dependencies
This file depends on global QMan setup from `qman_ccsr.c`, portal construction and cleanup functions from `qman.c`, DPAA portal resource indexes, Linux platform device APIs, CPU hotplug APIs, IRQ affinity APIs, cpumasks, DMA mask setup, and optional `CONFIG_FSL_PAMU` IOMMU/stash support.

## Integration Points
The portal driver bridges device-tree portal instances to the core QMan API. Other QMan users retrieve affine portals through `qman.c`, while `qman_test_stash.c` uses `qman_dma_portal` to DMA-map test frames. During kexec cleanup, the last probed portal path scans all FQIDs and calls `qman_shutdown_fq()`.

## Risks
Portal-to-CPU assignment assumes enough portal nodes for possible CPUs and skips extra portals after all CPUs are covered. CPU hotplug redirects IRQ affinity and stash destination to another online CPU, so incorrect cpumask state can affect performance or delivery. Cleanup iterates every possible FQID and can be slow. Error exits set `__qman_portals_probed = -1`, causing later users to see global failure.

## Test/Build Signals
Probe logs `Portal initialised, cpu N` on success. Defer behavior should occur until `qman_is_probed()` returns positive. Runtime health depends on successful CE/CI mapping, IRQ allocation in `qman_create_affine_portal()`, and absence of `portal init failed` or cleanup shutdown errors.
