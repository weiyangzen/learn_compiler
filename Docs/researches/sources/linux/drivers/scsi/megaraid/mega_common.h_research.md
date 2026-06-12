# Research: sources/linux/drivers/scsi/megaraid/mega_common.h

## Purpose

`mega_common.h` provides shared kernel-side infrastructure for newer MegaRAID low-level drivers. It defines a generic SCB, generic adapter soft state, SCSI-to-adapter mapping macros, DMA type/state constants, debug/assert helpers, and a small DMA block descriptor.

## Important APIs/Data Structures

- `scb_t` is a generic SCSI command control block containing driver-specific `ccb`, list linkage, serial number, associated `struct scsi_cmnd`, state, DMA direction/type, device channel/target, and completion status.
- SCB state flags are `SCB_FREE`, `SCB_ACTIVE`, `SCB_PENDQ`, `SCB_ISSUED`, `SCB_ABORT`, and `SCB_RESET`.
- DMA type constants are `MRAID_DMA_NONE`, `MRAID_DMA_WSG`, and `MRAID_DMA_WBUF`.
- `adapter_t` is the common low-level-driver soft state: tasklet, PCI device, SCSI host, locks, queue lists, SCB pools, device-id map, RAID-specific pointer, limits, IRQ, internal buffer, user-SCB pool, firmware/BIOS versions, CDB limits, high-availability flag, initiator ID, and detach state.
- Lock accessor macros provide named access to kernel/user free pools, pending list, and completed list locks.
- SCSI conversion macros such as `SCP2HOST`, `SCP2ADAPTER`, `SCP2CHANNEL`, `SCP2TARGET`, and `SCP2LUN` centralize extraction from `struct scsi_cmnd`.
- `MRAID_IS_LOGICAL`, `MRAID_IS_LOGICAL_SDEV`, and `MRAID_GET_DEVICE_MAP` translate Linux SCSI addressing to controller logical/physical addressing.
- `struct mraid_pci_blk` records a DMA-capable virtual address and DMA handle pair.

## Control Flow

This header supports the common runtime pattern:

1. Low-level probe code initializes `adapter_t`, queues, locks, limits, and driver-specific `raid_device`.
2. Queuecommand code allocates an `scb_t`, fills driver-specific `ccb`, and uses device-map macros to choose logical or physical firmware target addresses.
3. Pending, issued, and completed lists are protected by the lock macros.
4. Interrupt or tasklet completion uses `scb_t::status`, `scb_t::scp`, and driver-specific `ccb` to return results.
5. Management ioctl paths use the same adapter and user-SCB fields to share controller command resources.

## Dependencies

- Includes kernel PCI, interrupt, delay, block, list, module parameter, DMA mapping, and SCSI host/device/command headers.
- Expects a low-level driver to define `mraid_debug_level` when `LSI_DBGLVL` is used.
- The `adapter_t::raid_device` pointer is intentionally opaque and must be cast by each low-level driver, as `megaraid_mbox.h` does with `ADAP2RAIDDEV`.
- Device mapping assumes `LSI_MAX_CHANNELS` and `LSI_MAX_LOGICAL_DRIVES_64LD` table dimensions.

## Integration Points

- `megaraid_mbox.h` includes this header and extends it with mailbox-controller-specific state.
- `megaraid_mbox.c` relies on `adapter_t`, `scb_t`, state flags, lock macros, SCSI conversion macros, and device-map macros throughout probe, queueing, completion, reset, and management command handling.
- `megaraid_ioctl.h` is a sibling common interface: `adapter_t` contains user-command fields that the mailbox driver uses when registering with the management module.

## Risks

- `SCSIHOST2ADAP(host)` treats `host->hostdata` as a `caddr_t *`; the SCSI host allocation size must be sufficient and used consistently.
- `MRAID_GET_DEVICE_MAP` is a multi-statement macro without a `do { } while (0)` wrapper, so callers must use it carefully in statement contexts.
- The `device_ids` table is indexed by channel and target; incorrect `max_channel`, target bounds, or random-delete mapping can cause wrong target routing.
- `adapter_t::quiescent` is a `uint8_t`, while some users increment/decrement it as a counter; overflow or imbalance would stall I/O.
- The common `scb_t` name conflicts conceptually with the distinct legacy `scb_t` in `megaraid.h`.

## Test/Build Signals

- Build signals include correct resolution of Linux SCSI and PCI types and no macro misuse warnings.
- Runtime signals include correct SCSI host scan topology, logical-drive exposure on the virtual channel, physical-device passthrough on physical channels, and stable command list transitions under interrupt load.
- Error-path validation should cover abort/reset interactions with pending and completed lists.
- 32-bit and 64-bit builds should be checked because `caddr_t`, DMA handles, and hostdata casts are pointer-width-sensitive.
