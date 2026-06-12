# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu.c

## Purpose

This file is the core Marvell OcteonTX2/CN10K RVU Admin Function PCI driver. It owns module registration, RVU hardware discovery, block reset and resource accounting, PF/VF logical-function attachment, MSI-X allocation, mailbox processing, FLR cleanup, interrupt registration, SR-IOV enablement, firmware data mapping, and integration with CGX, PTP, MCS, NPA, NIX, NPC, CPT, SDP, devlink, and debugfs subsystems.

## Important APIs/Data Structures

- `struct pci_driver rvu_driver` binds the Admin Function PCI device.
- `struct rvu`, `struct rvu_hwinfo`, `struct rvu_block`, `struct rvu_pfvf`, `struct rsrc_bmap`, `struct mbox_wq_info`, and `struct rvu_work` are the main state carriers defined in `rvu.h` and used throughout this file.
- Resource bitmap helpers include `rvu_alloc_rsrc()`, `rvu_alloc_rsrc_contig()`, `rvu_free_rsrc()`, `rvu_rsrc_free_count()`, `rvu_alloc_bitmap()`, and `rvu_free_bitmap()`.
- Mapping helpers include `rvu_get_lf()`, `rvu_get_blkaddr()`, `rvu_get_blkaddr_from_slot()`, `rvu_get_pfvf()`, `rvu_get_hwvf()`, `rvu_get_nix_blkaddr()`, and `is_pffunc_map_valid()`.
- Mailbox handlers in this file cover ready, attach/detach resources, MSI-X offsets, free resource counts, VF FLR, hardware capabilities, VF permissions, and NDC sync.
- Lifecycle helpers include `rvu_setup_hw_resources()`, `rvu_free_hw_resources()`, `rvu_mbox_init()`, `rvu_register_interrupts()`, `rvu_flr_init()`, `rvu_enable_sriov()`, and their cleanup counterparts.

## Control Flow

- Module init registers the CGX, PTP, MCS, and RVU PCI drivers in order. Cleanup unregisters them in reverse order.
- `rvu_probe()` allocates `struct rvu` and `struct rvu_hwinfo`, enables the PCI device, requests BARs, sets DMA masks, obtains the PTP block, maps AF/PF register BARs, stores module profile names, discovers implemented blocks, resets blocks, sets hardware capability flags, and calls `rvu_setup_hw_resources()`.
- Hardware resource setup reads RVU/NPA/NIX/SSO/SSOW/TIM/CPT constants, initializes block descriptors and LF bitmaps, allocates PF/VF state, maps firmware data, configures MSI-X resource ownership, scans firmware-preconfigured LFs, initializes channels, NPC, CGX, exact match, MAC addresses, NPA, NIX, SDP, MCS, and CPT.
- AF-PF mailbox setup maps BAR4 mailbox regions, initializes down and up mailboxes, creates per-device work items, then interrupt handlers queue mailbox work. `rvu_process_mbox_msg()` dispatches message IDs through generated `MBOX_MESSAGES` switch cases.
- Resource attach requests validate availability, detach existing resources unless modifying, allocate block LFs, program LF config registers, update software maps, and assign MSI-X offsets. Failure paths detach resources allocated earlier in the request.
- Resource detach and FLR paths tear down block LFs, free NIX BPIDs and multicast state, reset LMT table entries, free NPC MCAM entries, reset MAC state, and call MCS FLR cleanup when present.
- Interrupt registration allocates MSI-X vectors, installs mailbox, PF/VF FLR, master-enable, and CPT interrupts, enables hardware interrupt masks, and pins mailbox/FLR IRQs to CPU 0.
- SR-IOV enablement sizes AF VFs by LBK channel availability, initializes AF-VF mailboxes, enables AF-VF interrupts, and calls `pci_enable_sriov()`.
- Remove/debug/error paths unwind debugfs/devlink/interrupt/workqueue/CGX/firmware/MCS/mailbox/SR-IOV/block/PTP/PCI state.

## Dependencies

- Linux PCI, MSI-X, DMA mapping, interrupt, workqueue, mutex, bitmap, sysfs/module, and delay APIs.
- Local headers `rvu.h`, `rvu_reg.h`, `ptp.h`, `mcs.h`, `rvu_trace.h`, `rvu_npc_hash.h`, and CN20K headers.
- Subsystem functions from NPA, NIX, NPC, CGX, CPT, SDP, MCS, devlink, debugfs, switch, representor, and CN10K/CN20K support files.
- Mailbox framework functions such as `otx2_mbox_regions_init()`, `otx2_mbox_alloc_msg()`, `otx2_mbox_msg_send()`, and response/reset helpers.

## Integration Points

- PF and VF drivers interact with this file almost entirely through mailbox messages and MSI-X offsets.
- `rvu_cgx.c` supplies MAC mapping, link event handling, and CGX/RPM mailbox handlers used after hardware setup.
- `ptp.c` supplies the PTP clock block referenced by `rvu->ptp`; firmware data controls `ptp_start()`.
- `rvu_cn10k.c` supplies channel base setup, programmable channel programming, CN10K NIX initialization, APR/LMT setup, and LMT reset used during FLR.
- Firmware data provides SCLK/RCLK, MAC addresses, MSI-X table base, PTP external-clock options, channel data, and alternate-AF interrupt notification state.
- CN20K-specific hooks branch mailbox memory, interrupts, NPC rules, and PF/VF encoding behavior.

## Risks

- Resource accounting spans hardware registers, bitmaps, LF-to-pcifunc maps, PF/VF counters, and MSI-X maps. Partial updates or missed unwind steps can leak LFs or expose stale mappings.
- `rvu_lookup_rsrc()` busy-waits without a timeout, so a hardware lookup hang can stall the caller.
- FLR teardown ordering is intentional: packet/work sources before SSO/SSOW before NPA. Reordering can leave live producers using freed pools.
- Mailbox processing rewrites `pcifunc` based on interrupt source. Bugs here could allow a PF/VF to act on another function's resources.
- Several cleanup paths call multiple subsystem exits; double-unwind or missed state guards could be harmful during probe failure.
- MSI-X resource setup remaps firmware-provided physical table addresses as IOVA; mapping failures or stale restoration can break interrupt delivery.

## Test/Build Signals

- Build signal: all generated mailbox handler names from `MBOX_MESSAGES` must resolve, and module init must link CGX/PTP/MCS/RVU drivers together.
- Probe signal: successful block discovery, firmware-data validation or graceful absence, hardware resource setup, mailbox init, interrupt registration, devlink registration, optional SR-IOV enablement, and PTP start.
- Mailbox signal: `READY`, `ATTACH_RESOURCES`, `DETACH_RESOURCES`, `MSIX_OFFSET`, `FREE_RSRC_CNT`, `GET_HW_CAP`, `NDC_SYNC_OP`, and `VF_FLR` should exercise distinct core paths.
- FLR signal: PF/VF reset should free LF resources, MCAM entries, LMT table overrides, MAC state, and MCS state without resource leaks.
- Remove signal: driver unload should unregister interrupts/workqueues/mailboxes, disable SR-IOV, reset blocks, restore MSI-X base, release firmware mapping, and drop the PTP reference.
