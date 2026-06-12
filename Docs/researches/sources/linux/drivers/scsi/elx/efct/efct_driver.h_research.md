# Research: sources/linux/drivers/scsi/elx/efct/efct_driver.h

## Purpose
`efct_driver.h` defines the central EFCT driver object and top-level constants shared by the Emulex Fibre Channel target driver. It pulls together Linux module/debugfs/firmware headers, EFCT hardware/I/O/transport headers, libefc definitions, and instance state used by `efct_driver.c` and peer EFCT modules.

## Important APIs/Data Structures
- `EFCT_DRIVER_NAME` and `EFCT_DRIVER_VERSION` identify the module as `"efct"` version `1.0.0.0`.
- `EFCT_DEFAULT_FILTER`, ISR time limit, FC SGL/DIF constants, watermark constants, BAR count, and MSI-X maximums define driver defaults and sizing.
- `struct efct_intr_context` binds an interrupt vector index to a `struct efct`.
- `struct efct` is the central per-adapter state: PCI device, mapped BARs, MSI-X count, attach flags, interrupt contexts, NUMA node, instance name/index, target state, transport pointer, libefc port, SCSI host, log settings, model/description, hardware object, filter/topology settings, xarray lookup, target I/O timeout, speed, and debugfs directory.
- `struct efct_fw_write_result` packages completion and status fields for asynchronous firmware writes.
- `extern struct list_head efct_devices` exposes the global instance list.

## Control Flow
This header has no executable flow, but it defines state transitions used by `efct_driver.c`: allocation initializes a `struct efct`, probe fills PCI/BAR/DMA fields, attach sets transport/libefc/hardware fields and `attached`, interrupts use `intr_context[]`, firmware write uses `efct_fw_write_result`, and remove/error paths consume the same state to detach and free resources.

## Dependencies
The header depends on Linux module, debugfs, firmware, EFCT common definitions, libefc, EFCT hardware, EFCT I/O, and EFCT transport headers. Those dependencies make `struct efct` visible as the common object passed across hardware, SCSI target, transport, and libefc code.

## Integration Points
- Included by `efct_driver.c` and likely by other EFCT implementation files needing the central adapter object.
- Links EFCT to libefc through `struct efc *efcport` and to target mode through `struct efct_scsi_tgt`.
- Links EFCT to Linux PCI and SCSI through `struct pci_dev`, BAR mappings, and `struct Scsi_Host`.
- Firmware update code uses `FW_WRITE_BUFSIZE` and `struct efct_fw_write_result`.

## Risks
- `struct efct` is a broad cross-subsystem object; changes can affect PCI, hardware queues, transport, target, debugfs, and libefc code at once.
- Fixed maxima such as `EFCT_PCI_MAX_REGS` and `MAX_PCI_INTERRUPTS` must stay aligned with supported adapters and probe logic.
- Fields such as `attached`, `efct_req_fw_upgrade`, and pointers to transport/libefc objects require clear ownership rules to avoid double detach or leaks.
- The global `efct_devices` declaration implies external list users need correct locking conventions, which are not documented in this header.

## Test/Build Signals
- Successful EFCT composite build verifies that all included headers and struct references agree.
- Compile-time failures after editing this header are likely to surface across several EFCT objects, not just `efct_driver.c`.
- Runtime validation should observe sane `struct efct` initialization during probe, correct interrupt context indexing, and clean pointer nulling during detach/remove.
