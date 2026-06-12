# Research: sources/linux/drivers/scsi/elx/efct/efct_driver.c

## Purpose
`efct_driver.c` is the top-level PCI/module driver for the Emulex EFCT Fibre Channel target stack. It initializes driver-wide SCSI target and FC transport support, probes supported PCI adapters, maps BARs, configures DMA and MSI-X interrupts, attaches the EFCT transport/hardware/libefc stack, handles firmware update/reset, and implements PCI error recovery.

## Important APIs/Data Structures
- Global `efct_devices` tracks allocated EFCT instances.
- `logmask` is a module parameter copied into each `struct efct`.
- `efct_libefc_templ` provides libefc callbacks for mailbox requests, ELS/BLS sends, nport/node lifecycle, SCSI initiator lifecycle, and hardware sequence free.
- `efct_device_alloc/free()` manage `struct efct` lifetime and list membership.
- `efct_setup_msix()` allocates MSI-X vectors and requests threaded IRQs that call `efct_intr_thread()`.
- `efct_pci_driver` registers probe/remove and PCI error handlers.

## Control Flow
Module init calls `efct_device_init()` to initialize target-driver support and register FC transport, then registers the PCI driver. Probe enables PCI memory access, sets bus mastering and MWI, requests PCI regions, allocates `struct efct` on the device NUMA node, maps memory BARs, sets a 64-bit coherent DMA mask, asks hardware setup how many interrupts are required, sets up MSI-X vectors, disables them temporarily, then calls `efct_device_attach()`.

Attach names the instance, sets defaults, identifies the model, allocates and attaches the transport, initializes hardware transport state, configures libefc with WWN and SLI information, enables interrupts, marks the device attached, and optionally requests firmware update. Firmware update loads `<model>.grp`, compares revision, writes firmware in 64 KiB coherent DMA chunks via `efct_hw_firmware_write()`, and resets/re-attaches the device when the firmware status requires it.

Remove detaches the device, tears down MSI-X, unmaps BARs, clears drvdata, frees the EFCT object, releases regions, and disables PCI. PCI error handling prepares for reset by detaching and tearing down interrupts, aborts I/O for recoverable paths, re-enables the PCI device after slot reset, re-establishes MSI-X, and reattaches the device.

## Dependencies
This file depends on `efct_driver.h`, EFCT hardware/transport/SCSI/unsolicited-frame headers, PCI core APIs, firmware loader APIs, DMA coherent allocation, threaded IRQs, Linux target/FC transport initialization from other EFCT files, and libefc protocol callbacks.

## Integration Points
- PCI IDs match `EFCT_DEVICE_LANCER_G6` and `EFCT_DEVICE_LANCER_G7`.
- Hardware integration flows through `efct_hw_setup()`, `efct_hw_process()`, `efct_hw_reset()`, `efct_hw_firmware_write()`, and related EFCT hardware helpers.
- Transport integration flows through `efct_xport_alloc/attach/initialize/control/detach/free`.
- libefc integration is established by `efct_efclib_config()` and `efcport_init()`.
- Linux firmware integration expects files named after model strings, such as `LPE31004.grp` or `LPE36000.grp`.
- PCI AER-style recovery uses `struct pci_error_handlers`.

## Risks
- Attach/detach is broad and stateful; failures must unwind transport, libefc, IRQ, BAR, PCI, and list resources in the right order.
- Firmware update occurs during attach and can trigger device reset/re-attach, increasing probe-time complexity.
- `efct_device_detach()` calls `efct_xport_detach()` twice, which is a notable maintenance risk unless the transport layer intentionally tolerates it.
- MSI-X setup requires exact vector counts from hardware setup; mismatches can break interrupt processing or recovery.
- BAR mapping iterates memory resources into a compact `reg[]` array; assumptions about BAR order are shared with hardware code.
- PCI error recovery detaches even in several paths, so re-entrancy and attached-state checks are important.

## Test/Build Signals
- Build requires `CONFIG_SCSI_EFCT` and all objects listed in `elx/Makefile`.
- Probe logs should show `efct`, successful region/DMA/MSI-X setup, attach, and optional firmware update status.
- Validation should cover normal probe/remove, missing firmware file, firmware same-version skip, firmware write failure, reset-required firmware status, MSI-X allocation failure, BAR unmap cleanup, and PCI error recovery callbacks.
