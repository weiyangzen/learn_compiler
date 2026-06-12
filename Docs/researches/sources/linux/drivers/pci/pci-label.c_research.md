# Research: sources/linux/drivers/pci/pci-label.c

## Purpose

This file exposes firmware-provided PCI device labels and instance indexes through sysfs. It prefers the ACPI PCI device-name _DSM and falls back to SMBIOS type 41 onboard-device records when ACPI naming is unavailable.

## Important APIs/Data Structures

- `device_has_acpi_name()` checks whether the PCI naming _DSM is available.
- `find_smbios_instance_string()` matches a PCI domain/bus/devfn to a DMI onboard-device record.
- `pci_dev_smbios_attr_group` exposes SMBIOS `label` and `index` attributes when visible.
- `dsm_get_label()` evaluates the ACPI DSM and returns label or index data.
- `pci_dev_acpi_attr_group` exposes ACPI `label` and `acpi_index` attributes when visible.

## Control Flow

Visibility callbacks decide which attribute group appears. If ACPI _DSM naming exists, SMBIOS attributes are hidden and ACPI attributes are shown. If ACPI naming is absent, SMBIOS attributes are visible only when a matching type 41 record exists. ACPI labels can be returned as either strings or UTF-16 buffers, with UTF-16 converted to UTF-8 for sysfs output.

## Dependencies

The file depends on DMI/SMBIOS support, ACPI DSM evaluation, NLS UTF-16 conversion, sysfs attributes, PCI domain/bus/devfn access, and `pci_acpi_dsm_guid` from PCI ACPI support.

## Integration Points

The exported attribute groups are included in PCI device sysfs groups by the PCI core. Tools such as biosdevname and inventory agents consume these labels to present firmware-friendly PCI device names.

## Risks

Firmware data may be absent, malformed, or inconsistent between ACPI and SMBIOS. ACPI package validation must be strict to avoid exposing bogus data. SMBIOS fallback is intentionally suppressed when ACPI naming is available, so firmware that advertises a broken DSM can hide otherwise useful SMBIOS labels.

## Test/Build Signals

- Build signal: ACPI and DMI sections compile conditionally based on config.
- Sysfs signal: devices with valid firmware naming expose `label`, `acpi_index`, or SMBIOS `index`.
- Encoding signal: UTF-16 ACPI buffers appear as UTF-8 strings with newline termination.
