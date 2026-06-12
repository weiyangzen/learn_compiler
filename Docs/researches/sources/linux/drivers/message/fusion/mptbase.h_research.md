# Research: sources/linux/drivers/message/fusion/mptbase.h

## Purpose

`mptbase.h` is the shared private contract for the Fusion MPT Linux driver family. It defines the driver version, adapter limits, request/reply frame wrappers, SCSI target/device abstractions, per-adapter state, management-command state, configuration-page parameters, logging include hook, and the exported base-driver entry points consumed by protocol drivers such as the ioctl, Fibre Channel SCSI, and LAN drivers in this work item.

## Important APIs and Data Structures

- `MPT_DRIVER_CLASS` assigns stable class ids for base, ioctl, SPI, FC, SAS, LAN, target-mode, and unknown protocol drivers.
- `struct mpt_pci_driver` is the base-driver registration shim for protocol-specific probe/remove callbacks.
- `MPT_FRAME_TRACKER` overlays free-list linkage and hardware message context fields; request frames rely on the callback index and request index encoded in `MsgContext`.
- `MPT_FRAME_HDR` is the generic request/reply frame wrapper. It can be viewed as MPI headers, SCSI IO request/reply, config reply, default reply, or frame tracker storage.
- `SYSIF_REGS` describes IOC doorbell, diagnostic, interrupt, FIFO, host-index, and reset registers used by the base layer.
- `VirtTarget` and `VirtDevice` are mid-layer-private SCSI target/LUN records. FC code fills target id/channel from rport discovery; ioctl code reads them for target reporting.
- `MPT_MGMT` serializes and completes internal management commands. It carries a mutex, completion, reply buffer, sense buffer, status bitmask, completion code, and saved message context.
- `MPT_IOCTL_EVENTS` is the cached event-log entry format shared with ioctl reporting.
- `SpiCfgData`, `SasCfgData`, `RaidCfgData`, and `FcCfgData` hold bus-specific configuration-page state.
- `struct mptfc_rport_info` links FC transport rports to FC Device Page 0 data and SCSI targets.
- `MPT_SCSI_HOST` is the SCSI protocol driver's host-private wrapper around `MPT_ADAPTER`.
- `MPT_ADAPTER` is the central per-IOC object. It owns PCI/MMIO handles, request/reply pools, chain buffers, SCSI sense pool, protocol config pages, event log, firmware cache, callback contexts, netdev/SCSI host links, SAS/FC work items, management command channels, reset/task-management flags, lookup tables, and DMA geometry.
- `CONFIGPARMS` is the common input block for `mpt_config()`.
- Public base entry points include adapter attach/detach, callback/event/reset registration, device-driver registration, message-frame allocation/submission/freeing, handshake requests, adapter verification, reset handlers, config-page access, firmware memory management, RAID helpers, task-management flags, and firmware halt.

## Control Flow

This header does not implement executable control flow, but it defines the control model used by the protocol drivers:

1. A protocol driver registers a reply callback with `mpt_register()` and optionally event/reset handlers.
2. The driver obtains `MPT_FRAME_HDR` objects with `mpt_get_msg_frame()`, fills MPI request data, and submits through normal, high-priority, or handshake paths.
3. The base interrupt path decodes `MsgContext` back into request index and callback index, then invokes the registered `MPT_CALLBACK`.
4. Management flows set `MPT_MGMT_STATUS_PENDING`, save the message context, wait on a completion, and rely on reset handlers to mark `MPT_MGMT_STATUS_DID_IOCRESET` when an IOC reset interrupts a command.
5. SCSI and FC target state is shared through `VirtTarget`, `VirtDevice`, `MPT_SCSI_HOST`, and `MPT_ADAPTER::fc_rports`.

## Dependencies

The file depends on Linux kernel PCI, mutex, procfs, SCSI, list, spinlock, workqueue, completion, and DMA types through included kernel headers and through consumers. It imports the LSI MPI protocol definitions from `lsi/mpi*.h`. It includes `mptdebug.h` after `MPT_ADAPTER` is defined so debug helpers can take adapter pointers.

## Integration Points

- `mptctl.c` uses `MPT_MGMT`, `MPT_ADAPTER`, `MPT_FRAME_HDR`, `VirtDevice`, event-log state, and public frame/config/reset APIs.
- `mptfc.c` uses `MPT_SCSI_HOST`, `VirtTarget`, `VirtDevice`, `FcCfgData`, `mptfc_rport_info`, SCSI queue constants, and registration/reset/event APIs.
- `mptlan.c` uses `MPT_ADAPTER`, frame APIs, reset/event registration, LAN config pages, netdev pointer, and protocol flag formatting.
- `mptdebug.h` is included here, making debug macros available to all source files after they include `mptbase.h`.
- The base module is expected to define `ioc_list`, `mpt_fwfault_debug`, and all `extern` functions declared here.

## Risks

- `MPT_ADAPTER` is a very broad shared object; small field semantic changes can affect ioctl, FC, LAN, SAS, SPI, and base interrupt/reset logic.
- Several fields are duplicated in this snapshot, such as `device_missing_delay` and the `probe` member in `struct mpt_pci_driver`, which is a source-level anomaly to account for during compiler or parser work.
- `MPT_FRAME_TRACKER` depends on exact layout overlap with hardware message headers; any structure packing or endian mishandling can corrupt callback routing.
- Pointer-to-32-bit casts in `CAST_PTR_TO_U32`/`CAST_U32_TO_PTR` are explicitly compatibility-sensitive.
- Management status is bitwise and shared across interrupt, ioctl, timeout, and reset paths; missing a clear or completion can hang user or kernel management commands.
- `MPT_INDEX_2_RFPTR` uses `ioc->req_sz` for reply frame indexing, which should be treated as historical driver behavior rather than generalized layout guidance.

## Test and Build Signals

- Build coverage should compile all consumers with `CONFIG_FUSION`, `CONFIG_FUSION_LOGGING`, `CONFIG_COMPAT`, and 32-bit/64-bit variants because this header changes macro bodies and ABI helpers under those options.
- Parser/compiler tests should include the union overlays, function-pointer typedefs, bitmask macros, repeated field names in this snapshot, and many `extern` declarations.
- Runtime smoke signals for consumers are successful callback registration, message frame allocation/submission, management command completion, IOC reset recovery, and SCSI/FC/LAN driver probe using the same `MPT_ADAPTER` contract.
