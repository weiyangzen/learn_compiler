# Research: sources/linux/drivers/pci/pcie/edr.c

## Purpose

`edr.c` implements ACPI PCI Error Disconnect Recover support for firmware-assisted DPC recovery. It installs ACPI notify handlers on PCIe ports, locates the DPC port for an EDR event, processes the DPC error, runs PCIe recovery, and reports success or failure back to firmware with `_OST`.

## Important APIs/Data Structures

The important exported hooks are `pci_acpi_add_edr_notifier()` and `pci_acpi_remove_edr_notifier()`. Internal ACPI helpers include `acpi_enable_dpc()`, `acpi_dpc_port_get()`, and `acpi_send_edr_status()`. Constants define the PCI Firmware `_DSM` functions for enabling DPC and locating the DPC port, plus `_OST` success/failure status values.

## Control Flow

Notifier setup checks for an ACPI companion, installs `edr_handle_event()` as a system notify handler, then calls the optional enable-DPC `_DSM`. If enabling fails, the notifier is removed. Event handling filters for `ACPI_NOTIFY_DISCONNECT_RECOVER`, logs the event, locates the DPC port with the optional locate `_DSM` or defaults to the notified device, validates DPC capability and trigger status, then calls `dpc_process_error()`, clears raw AER status, and invokes `pcie_do_recovery()` with frozen channel state and `dpc_reset_link()`.

After recovery, the handler clears device status and sends `_OST` success when the result is `PCI_ERS_RESULT_RECOVERED`; otherwise it sends failure. The DPC port reference is released at the end.

## Dependencies

The file depends on ACPI companion devices, PCI ACPI DSM GUIDs, ACPI notify and `_OST` evaluation, PCIe DPC helpers, raw AER status clearing, and PCIe error recovery. It is configured by `CONFIG_PCIE_EDR`, which depends on DPC and ACPI.

## Integration Points

`portdrv.c` can install/remove EDR notifiers through PCI/ACPI integration paths. `dpc.c` supplies the DPC error processing and link reset logic. `err.c` supplies `pcie_do_recovery()` through the PCI private header. EDR is the hybrid model where firmware signals the event but the OS performs recovery and reports status.

## Risks

Firmware return values are a major risk. Malformed `_DSM` objects, failed locate operations, or invalid DPC trigger status prevent recovery. The code treats both fatal and nonfatal DPC-triggered EDR events as frozen because the link is already down, which is appropriate for DPC but can surprise callers expecting severity distinction. Missing `_OST` or wrong BDF reporting can leave firmware with stale state.

## Test/Build Signals

Build signals include `CONFIG_PCIE_EDR`, `CONFIG_PCIE_DPC`, and `CONFIG_ACPI`. Runtime signals include notifier installation/removal logs, `EDR event received`, successful DPC port location, DPC error logs, recovery result logs, and firmware-visible `_OST` success or failure. Negative testing should exercise absent ACPI companion, missing optional DSMs, non-integer DSM returns, no DPC capability, and invalid trigger status.
