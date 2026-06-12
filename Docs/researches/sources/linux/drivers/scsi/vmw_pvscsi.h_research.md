# Research: sources/linux/drivers/scsi/vmw_pvscsi.h

## Purpose
`vmw_pvscsi.h` defines the VMware PVSCSI hardware/software interface used by `vmw_pvscsi.c`: PCI ID, driver version, MMIO register offsets, command opcodes, command descriptor formats, ring state layouts, request/completion/message descriptors, status codes, interrupt bits, and ring capacity constants.

## Important APIs/Data Structures
- `enum HostBusAdapterStatus` lists PVSCSI host adapter completion statuses that the driver maps to SCSI host result codes.
- `enum ScsiDeviceStatus` defines device status values used in config and completion descriptors.
- `enum PVSCSIRegOffset` names MMIO offsets for commands, command data/status, interrupt status/mask, debug, and kick registers.
- `enum PVSCSICommands` names low-level adapter commands for reset, issue SCSI, setup rings, reset bus/device, abort, config, message ring setup, device unplug, and request-call threshold.
- Command descriptor structs define the payloads written through the command-data register: reset device, config, request threshold, abort, setup rings, and setup message ring.
- `struct PVSCSIRingsState` is the shared producer/consumer index page for request, completion, and optional message rings.
- `struct PVSCSIRingReqDesc`, `struct PVSCSISGElement`, `struct PVSCSIRingCmpDesc`, and `struct PVSCSIRingMsgDesc` are the packed ring entries consumed or produced by the device.
- `PVSCSI_MEM_SPACE_SIZE` and related constants describe the required MMIO BAR size.

## Control Flow
This header is declarative. The driver writes `PVSCSI_CMD_SETUP_RINGS` with page frame numbers for the rings and shared state page, optionally writes `PVSCSI_CMD_SETUP_MSG_RING`, submits SCSI commands by writing request descriptors and advancing `reqProdIdx`, and handles completions by reading completion descriptors until `cmpConsIdx` catches `cmpProdIdx`. Interrupt status bits report completion and message events, and doorbell registers kick read/write or non-read/write I/O.

## Dependencies
- Linux fixed-width integer types and `PAGE_SIZE`.
- `vmw_pvscsi.c` relies on all hardware-facing structures being `__packed`.
- PCI probing depends on `PCI_DEVICE_ID_VMWARE_PVSCSI`.

## Integration Points
- Included only by the VMware PVSCSI driver source in this work item.
- Status enum values are consumed by completion translation in `pvscsi_complete_request()`.
- Ring size constants determine `can_queue`, coherent allocation sizes, command context count, and module parameter bounds.
- Message descriptor types drive hot-add/hot-remove handling in the driver's message workqueue.

## Risks
- Hardware ABI structures must remain packed and size-stable; descriptor-size drift would break ring interpretation by the hypervisor.
- `MASK(n)` uses `1 << n`; callers must avoid shifts at or above the width of `int`.
- Request descriptors restrict CDBs to 16 bytes in this interface; out-of-band CDB is defined but not implemented by the driver.
- The comments document command support probing for message rings; driver code must continue checking command status before enabling optional features.

## Test/Build Signals
- Build validates that the driver can include the header with kernel PCI, SCSI, and DMA types.
- `BUILD_BUG_ON(PVSCSI_MSG_LAST != 2)` in the C file is a guard that the message enum shape matches driver assumptions.
- Runtime validation should confirm ring entry sizes, page-count limits, interrupt masks, and config-page command behavior against VMware virtual hardware.
