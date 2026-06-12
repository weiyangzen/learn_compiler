# Research: sources/linux/drivers/pci/pcie/aer.c

## Purpose

`aer.c` implements the PCIe Advanced Error Reporting service driver and supporting PCI core AER helpers. It enables AER on native-controlled devices, saves/restores AER state, exposes AER statistics and ratelimit sysfs attributes, handles Root Port/RCEC AER interrupts, logs detailed errors, and drives PCIe error recovery for nonfatal and fatal errors.

## Important APIs/Data Structures

Important internal structures are `struct aer_err_source`, which snapshots Root Error Status and Error Source ID, `struct aer_rpc`, which stores the Root Port/RCEC device plus a FIFO of pending sources, and `struct aer_info`, which stores per-device and root-port error counters plus ratelimit state.

Exported or cross-file APIs include `pci_no_aer()`, `pci_aer_available()`, `pcie_aer_is_native()`, `pci_aer_clear_nonfatal_status()`, `pci_aer_clear_fatal_status()`, `pci_aer_raw_clear_status()`, `pci_aer_clear_status()`, `pci_save_aer_state()`, `pci_restore_aer_state()`, `pci_aer_init()`, `pci_aer_exit()`, `pci_print_aer()`, `aer_get_device_error_info()`, `aer_print_error()`, and, when enabled, ACPI/APEI recovery queue handling.

## Control Flow

Initialization discovers the AER extended capability, allocates `aer_info`, creates a save buffer, clears status, enables reporting when AER is native and MSI is available, and applies ECRC policy when configured. The service probe accepts Root Ports and RCECs, allocates `aer_rpc`, requests a threaded IRQ, enables CXL RCH internal errors when applicable, and enables Root Port AER interrupts.

The hard IRQ reads Root Error Status and Error Source ID, clears root status, queues the snapshot in the FIFO, and wakes the threaded handler. The threaded handler dequeues each source, increments root counters, separates correctable and uncorrectable cases, finds source devices by Requester ID and/or device AER status, logs them subject to ratelimits, and processes each source. Correctable errors are cleared and optionally reported to driver `cor_error_detected`; nonfatal/fatal errors call `pcie_do_recovery()` with `aer_root_reset()`.

## Dependencies

The file depends on PCI config access, PCIe capability helpers, kfifo, IRQs, workqueues, RAS trace/event infrastructure, optional ACPI APEI/GHES, CXL RCH hooks declared in `portdrv.h`, and PCI recovery declarations in `pci.h`.

## Integration Points

It registers a `pcie_port_service_driver` named `aer` for `PCIE_PORT_SERVICE_AER`. It integrates with `portdrv.c` for service device creation and IRQ assignment, `err.c` through `pcie_do_recovery()`, `dpc.c` through shared `aer_err_info` logging/clearing helpers, `aer_cxl_rch.c` for CXL RCH internal-error routing, and `pci.h` for exported AER core helpers and sysfs attribute groups.

## Risks

Key risks are interrupt loss or livelock around FIFO overflow, incorrect native ownership checks causing firmware/OS conflicts, clearing status before details are collected, ratelimit hiding important diagnostics, source-device misidentification on platforms with bad AER Source IDs, and reset behavior differences between Root Ports, RCECs, and RCiEPs. ECRC policy changes can also affect performance or data-integrity expectations.

## Test/Build Signals

Build signals include `CONFIG_PCIEAER`, `CONFIG_PCIE_ECRC`, `CONFIG_ACPI_APEI_PCIEAER`, and `CONFIG_CXL_RAS` coverage. Runtime signals include AER service probe logs, AER sysfs statistics and ratelimit attributes, trace events from `trace_aer_event`, correct handling of injected errors, recovery success/failure logs, root status clearing, and absence of firmware ownership conflicts when AER is not native.
