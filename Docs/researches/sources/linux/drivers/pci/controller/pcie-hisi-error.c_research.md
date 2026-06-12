# Research: sources/linux/drivers/pci/controller/pcie-hisi-error.c

## Purpose
This file implements ACPI/GHES-based PCIe controller error handling for HiSilicon HIP SoCs. It listens for vendor-specific APEI hardware error records, prints decoded controller error details, and attempts recovery for recoverable errors by removing the affected root port, invoking an ACPI reset method, and rescanning the root bus.

## Important APIs/Data Structures
`struct hisi_pcie_error_data` mirrors the firmware error payload: validity bits, version and topology identifiers, submodule ID, core/port ID, severity, error type, and 33 miscellaneous registers. `struct hisi_pcie_error_private` holds the GHES notifier block and device pointer. `hisi_pcie_sec_guid` identifies the vendor error section. The string tables map submodule and severity enums to log text.

Important functions are `hisi_pcie_notify_error()` for GHES notification filtering, `hisi_pcie_handle_error()` for decoding and dispatching recovery, `hisi_pcie_port_do_recovery()` for PCI device removal/reset/rescan, and `hisi_pcie_port_reset()` for invoking ACPI method `RST`.

## Control Flow
Probe allocates private state and registers `hisi_pcie_notify_error()` through `devm_ghes_register_vendor_record_notifier()`. When GHES reports a vendor record, the notifier imports and compares the section GUID, reads the device `socket` property, ignores records for other sockets, and passes the payload to `hisi_pcie_handle_error()`. The handler validates `val_bits`, prints fields that firmware marked valid, dumps valid `ERR_MISC` entries, and only attempts recovery for `HISI_PCIE_ERR_SEV_RECOVERABLE`.

Recovery locates the ACPI PCI root parent, finds the Linux root bus, computes the root-port devfn from the reported core/port IDs, obtains the PCI device, stops and removes that root port under PCI core locking, calls ACPI `RST(chip_id, core_id, core_port_id)`, sleeps one second for endpoint readiness, then rescans the root bus.

## Dependencies
The file depends on ACPI, GHES vendor-record notification, ACPI PCI root lookup, Linux PCI bus removal/rescan APIs, device properties, and platform-driver matching by ACPI HID `HISI0361`.

## Integration Points
Firmware supplies the vendor CPER section with GUID `B2889FC9-E7D7-4F9D-A867-AF42E98BE772`. ACPI supplies the platform device, the `socket` property used for filtering, the PCI root object, and the `RST` control method used for hardware reset. The PCI core supplies `pci_stop_and_remove_bus_device_locked()`, `pci_rescan_bus()`, and reference management for the affected root port.

## Risks
The recovery path assumes firmware core/port identifiers map cleanly to PCI root-port devfn values. A missing or failing ACPI `RST` method leaves the port removed without successful recovery. Recovery is only attempted for records whose socket matches the platform device property, so incorrect firmware properties suppress handling. The one-second wait is conservative but fixed; hardware needing longer readiness could still rescan too early. Non-recoverable severities are logged but not acted on.

## Test/Build Signals
Build requires ACPI, GHES, platform driver support, and PCI core APIs. Runtime validation requires firmware capable of injecting or reporting the HiSilicon vendor record. Expected signals are log lines beginning with `HISI : HIP : PCIe controller error`, decoded valid fields, `ERR_MISC_n` dumps, and either successful root-bus rescan after a recoverable error or clear log messages when the root port or `RST` method is unavailable.
