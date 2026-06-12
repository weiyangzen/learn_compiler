# Research: sources/linux/drivers/scsi/megaraid/megaraid_mbox.h

## Purpose

`megaraid_mbox.h` is the mailbox low-level driver header. It binds the generic MegaRAID common layer to mailbox-controller-specific PCI IDs, module version strings, command limits, DMA-backed command-control structures, controller soft state, and memory-mapped register helpers.

## Important APIs/Data Structures

- Version constants are `MEGARAID_VERSION` and `MEGARAID_EXT_VERSION`.
- PCI device and subsystem constants name supported Dell, LSI, Intel, AMI, and related mailbox-generation controllers.
- Command/resource limits include `MBOX_MAX_SCSI_CMDS`, `MBOX_MAX_USER_CMDS`, `MBOX_DEF_CMD_PER_LUN`, `MBOX_DEFAULT_SG_SIZE`, `MBOX_MAX_SG_SIZE`, `MBOX_MAX_SECTORS`, `MBOX_TIMEOUT`, reset waits, and internal buffer size.
- `mbox_ccb_t` is the per-command mailbox control block. It holds raw/typed mailbox pointers, mailbox DMA handle, 32/64-bit scatter-gather lists, passthrough/extended-passthrough packets, their DMA handles, and buffer DMA handle.
- `mraid_device_t` is the mailbox-specific controller state attached to generic `adapter_t::raid_device`. It owns the aligned shared mailbox, mailbox lock, memory-mapped base, DMA pools, kernel/user CCB arrays, user mailboxes, physical drive state, channel class, sysfs command resources, random-delete state, and current logical-drive map.
- `ADAP2RAIDDEV`, `MAILBOX_LOCK`, and `IS_RAID_CH` are conversion/helper macros.
- `RDINDOOR`, `RDOUTDOOR`, `WRINDOOR`, and `WROUTDOOR` wrap memory-mapped doorbell registers.

## Control Flow

This header supports the mailbox driver lifecycle:

1. Probe code allocates `mraid_device_t` and attaches it to the common `adapter_t`.
2. Initialization creates DMA pools for `mbox_ccb_t` components and fills `ccb_list` for kernel SCSI commands and `uccb_list` for management commands.
3. Queueing code fills an `mbox_ccb_t`, copies it to the shared mailbox, and rings the inbound doorbell.
4. Interrupt code reads the outbound doorbell, pulls completed command IDs from the shared mailbox, and schedules the tasklet.
5. Sysfs and management paths reuse `sysfs_uioc`, user command CCBs, and `umbox64`.

## Dependencies

- Includes `mega_common.h`, `mbox_defs.h`, and `megaraid_ioctl.h`.
- Depends on memory-mapped I/O accessors `readl` and `writel` through kernel headers included by the common header.
- The register offsets used in `RDINDOOR`/`WRINDOOR` and `RDOUTDOOR`/`WROUTDOOR` are controller ABI details.
- `mraid_device_t` assumes resource counts from this header match the arrays and loops in `megaraid_mbox.c`.

## Integration Points

- `megaraid_mbox.c` is the direct implementation user of every major type and macro here.
- `mega_common.h` supplies the generic adapter and SCB fields into which mailbox-specific CCBs are plugged.
- `megaraid_ioctl.h` supplies `uioc_t` and management-module constants for `sysfs_uioc` and CMM registration.
- Sysfs attributes in `megaraid_mbox.c` use `curr_ldmap`, `random_del_supported`, and management app handles to report logical-drive mapping.

## Risks

- The include guard `_MEGARAID_H_` is similar to the legacy `megaraid.h` guard `__MEGARAID_H__`; accidental include confusion would be subtle but the symbols differ enough to matter.
- Doorbell register offsets are hard-coded; use on unsupported hardware could hang or corrupt controller state.
- `MBOX_MAX_SG_SIZE` caps firmware-reported SG length to 32, while legacy definitions mention larger limits; the mailbox driver must stay consistent with its DMA pool sizing.
- `mraid_device_t` has shared sysfs command resources protected by a mutex; any bypass of that mutex risks command buffer reuse races.
- User-command mailbox arrays and SCSI-command arrays share completion ID space by offset, so bounds mistakes in completion handling can index the wrong pool.

## Test/Build Signals

- Successful compile of `megaraid_mbox.c` validates the type relationships with common, mailbox, and ioctl headers.
- Runtime probe should confirm supported PCI IDs, MMIO mapping, mailbox alignment, interrupt registration, and DMA pool creation.
- I/O tests should cover logical reads/writes, physical passthrough, extended CDB devices, management ioctls, and sysfs logical-drive reporting.
- Error-path tests should cover reset wait windows, firmware busy mailbox handling, and random-delete quiescing.
