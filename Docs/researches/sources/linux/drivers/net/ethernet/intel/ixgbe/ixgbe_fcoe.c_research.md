# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_fcoe.c

## Purpose

`ixgbe_fcoe.c` implements Fibre Channel over Ethernet offload support for ixgbe hardware. It manages FCoE Direct Data Placement (DDP), FCoE Sequence Offload (FSO) transmit setup, FCoE/FIP receive steering registers, DDP DMA pool resources, offload enable/disable lifecycle, WWN derivation, HBA information reporting, and FCoE traffic-class lookup.

This file is an optional subsystem that depends on FCoE-related kernel support and hardware capability flags. It is not part of the generic packet path unless FCoE features are enabled.

## Important APIs/Data Structures

- DDP lifecycle: `ixgbe_fcoe_ddp_get()`, `ixgbe_fcoe_ddp_target()`, `ixgbe_fcoe_ddp_put()`, and internal `ixgbe_fcoe_ddp_setup()` allocate, program, complete, and free per-XID DDP contexts.
- Receive completion: `ixgbe_fcoe_ddp()` interprets Rx descriptor FCoE/DDP status, maps frames to XIDs, updates DDP length/error state, and decides whether the skb should continue to the upper layer.
- Transmit offload: `ixgbe_fso()` validates FCoE GSO, derives SOF/EOF flags, updates skb header offsets, configures context descriptor values, and marks the Tx buffer with FCoE/checksum/TSO flags.
- Resource management: `ixgbe_setup_fcoe_ddp_resources()`, `ixgbe_free_fcoe_ddp_resources()`, `ixgbe_fcoe_dma_pool_alloc()`, and `ixgbe_fcoe_dma_pool_free()` manage per-CPU DMA pools and the shared extra DDP buffer.
- Feature lifecycle: `ixgbe_fcoe_enable()` and `ixgbe_fcoe_disable()` manage reference counting, feature flags, queue reallocation, FCoE MTU exposure, and netdev feature changes.
- Hardware configuration: `ixgbe_configure_fcoe()` programs EtherType filters, FCoE redirection tables, FIP queue routing, and FCoE Rx control registers.
- Reporting helpers: `ixgbe_fcoe_get_wwn()`, `ixgbe_fcoe_get_hbainfo()`, and `ixgbe_fcoe_get_tc()`.

## Control Flow

DDP setup starts from libfc/libfcoe through the netdev FCoE callbacks. The wrapper selects initiator or target mode and calls `ixgbe_fcoe_ddp_setup()`. Setup validates netdev, XID range, adapter reset/down state, existing DDP context, and pool availability. It maps the SCSI scatterlist for DMA, allocates a DMA-backed user descriptor list from the current CPU pool, converts SG entries into aligned 4 KB DDP buffers, handles the hardware extra-buffer workaround when the last buffer exactly fills the hardware buffer size, and programs either X550 direct DDP registers or older indirect DDP registers under `fcoe->lock`.

DDP completion runs through `ixgbe_fcoe_ddp_put()`. It validates the XID and active context, invalidates the hardware context when an error is recorded, waits briefly if hardware still reports the context valid, unmaps the SG list if needed, frees the descriptor-list DMA pool allocation, clears the software context, and returns the DDPed byte length.

Receive DDP status handling in `ixgbe_fcoe_ddp()` checks descriptor FCoE CRC/error status, locates the Fibre Channel header with or without VLAN, derives the exchange ID from OX_ID or RX_ID based on exchange context, validates DDP context, and reacts to hardware status. Pure DDP data returns `0` to suppress upper-layer skb delivery, FCP response unmaps SG state and may return the DDPed length, and target-mode last-sequence data appends a trailer so the upper layer does not drop the partial frame.

Enable/disable flow stops the running netdev, toggles FCoE state and DDP pool tracking, updates netdev feature exposure, rebuilds the interrupt/queue scheme, and reopens the netdev if it was running.

## Dependencies

- Includes local `ixgbe.h`.
- Uses Linux Ethernet, VLAN, DMA pool, per-CPU, PCI, netdev, and skb helpers.
- Uses SCSI and Fibre Channel headers from `scsi_cmnd.h`, `scsi_device.h`, `fc_fs.h`, `fc_fcoe.h`, `libfc.h`, and `libfcoe.h`.
- Depends on ixgbe hardware register definitions for FCoE filter, redirection, DDP context, FCRX control, and Tx context descriptor programming.
- Depends on adapter state bits and flags such as `__IXGBE_DOWN`, `__IXGBE_RESETTING`, `IXGBE_FLAG_FCOE_CAPABLE`, `IXGBE_FLAG_FCOE_ENABLED`, `IXGBE_FLAG_SRIOV_ENABLED`, and optional DCB configuration.

## Integration Points

- DDP setup/target/done functions are intended for netdev FCoE operations called by libfc/libfcoe upper-layer drivers.
- `ixgbe_configure_fcoe()` integrates with adapter start/configure paths to program filters and queue steering when FCoE CRC/offload features are active.
- `ixgbe_fso()` integrates with the Tx path and writes an ixgbe context descriptor before normal Tx mapping.
- `ixgbe_fcoe_enable()` and `ixgbe_fcoe_disable()` integrate with netdev operations, feature negotiation, queue allocation, and interrupt-scheme rebuild.
- Ettool statistics and channel management include FCoE-specific entries and limits when FCoE support is compiled.
- DCB integration is limited to `ixgbe_fcoe_get_tc()`, which maps the configured FCoE user priority to a traffic class when `CONFIG_IXGBE_DCB` is enabled.

## Risks

- `ixgbe_fcoe_enable()` increments `fcoe->refcnt` before capability and already-enabled checks. Repeated failing calls can affect later disable semantics.
- `ixgbe_fcoe_ddp_enable()` can fail allocation, but `ixgbe_fcoe_enable()` does not check its return value before setting `IXGBE_FLAG_FCOE_ENABLED`.
- DDP setup uses `get_cpu()` and has multiple failure exits; every path must balance `put_cpu()`, DMA unmapping, pool freeing, and context clearing. The visible paths are structured for this, but this area is sensitive to future edits.
- Hardware programming differs for X550 versus older devices. Register sequencing and locking assumptions are hardware-specific.
- DDP buffer alignment rules are strict: non-initial buffers must be buffer-aligned, non-final buffers must end on buffer boundaries, and the descriptor list is capped by `IXGBE_BUFFCNT_MAX`.
- Enable/disable rebuilds queues and interrupt scheme while changing features; failures in stop/open or queue initialization are not deeply handled in this file.

## Test/Build Signals

- Build coverage requires the FCoE-related kernel headers and driver configuration to provide all netdev, libfc/libfcoe, and ixgbe FCoE symbols.
- Runtime smoke tests include enabling/disabling FCoE offload, verifying `netdev->fcoe_ddp_xid`, checking FCoE/FIP filter programming, and confirming queue reallocation completes.
- DDP tests should cover initiator and target setup, invalid XID, no pool, SG DMA map failure, too many buffers, unaligned SG layouts, successful DDP receive, FCP response cleanup, and error invalidation.
- Tx tests should cover FCoE GSO and non-GSO frames with valid and invalid SOF/EOF values.
- HBA/WWN reporting should be checked with valid and invalid SAN MAC/prefix data.
