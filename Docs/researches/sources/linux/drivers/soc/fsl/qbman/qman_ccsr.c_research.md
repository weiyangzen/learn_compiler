# Research: sources/linux/drivers/soc/fsl/qbman/qman_ccsr.c

## Purpose
This file initializes and manages the global QMan CCSR register block. It discovers the hardware revision, sets up private FQD/PFDR memory, seeds resource allocators, configures global scheduling and direct-connect behavior, handles global QMan error interrupts, and exposes probe/cleanup status to the portal driver.

## Important APIs/Data Structures
Global exported state includes `qman_ip_rev`, `qm_channel_pool1`, and `qm_channel_caam`. Important helpers include `qm_ccsr_in()`, `qm_ccsr_out()`, `qm_set_memory()`, `qm_init_pfdr()`, `qman_resource_init()`, `qman_is_probed()`, `qman_requires_cleanup()`, `qman_done_cleanup()`, `__qman_liodn_fixup()`, and `qman_set_sdest()`. Error decoding uses `struct qman_hwerr_txt`, `struct qman_error_info_mdata`, and small ECIR/EADR accessors.

## Control Flow
`fsl_qman_probe()` maps the CCSR resource, reads and normalizes the IP revision, initializes reserved private memory for FQD and PFDR, calls `qman_init_ccsr()`, installs the shared error IRQ, creates gen_pools for FQIDs, pool channels, and CGR IDs, seeds those pools, allocates the FQ table, creates the portal workqueue, and marks QMan as probed. `qman_init_ccsr()` programs memory windows and thresholds, initializes PFDRs unless memory was already programmed, configures initiator/HID/scheduling defaults, and disables hardware enqueue ERN handling for direct-connect portals.

## Dependencies
The file depends on `qman_priv.h`, the reserved memory helper `qbman_init_private_mem()`, Linux platform and IRQ APIs, genalloc, big-endian MMIO accessors, and architecture-specific PPC compatibility paths. Portal setup in `qman_portal.c` waits on `qman_is_probed()` and uses the SDQCR pool mask created here.

## Integration Points
`qman_portal.c` calls `qman_liodn_fixup()`, `qman_set_sdest()`, `qm_get_pools_sdqcr()`, and cleanup status APIs. `qman.c` consumes the gen_pool globals and `qman_ip_rev` to implement allocation, channel logic, CGR target format, and revision-specific portal behavior.

## Risks
Incorrect FQD/PFDR reserved-memory size, alignment, or zeroing can corrupt QMan internal state. Revision checks alter channel IDs and register offsets, so unrecognized hardware fails probe. `qman_resource_init()` loops over `cgrid_num` while building the pool-channel SDQCR mask, which is suspicious because pool-channel count and CGR count are distinct. Error IRQ handling disables some recurring errors, which can hide repeated low-water or enqueue-blocked conditions after first report.

## Test/Build Signals
Build requires `CONFIG_FSL_DPAA`/QMan definitions and reserved-memory support. Probe success is indicated by `__qman_probed = 1`, initialized gen_pools, and absence of `CCSR setup failed`, private memory allocation failures, or unsupported revision logs. Runtime error interrupt messages are the primary signal for ECC, invalid command, invalid enqueue/dequeue, and PFDR watermark problems.
