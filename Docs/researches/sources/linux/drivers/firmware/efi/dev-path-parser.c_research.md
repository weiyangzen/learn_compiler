# Research: sources/linux/drivers/firmware/efi/dev-path-parser.c

## Purpose
This file parses EFI Device Path nodes and resolves them to instantiated Linux `struct device` objects. It currently supports basic ACPI nodes, PCI hardware nodes, and end-of-path nodes.

## Important APIs/Data Structures
The public API is `efi_get_device_by_path()`, which updates a caller's path pointer and remaining length while returning a referenced device or `ERR_PTR`. Internal parsers handle `struct efi_dev_path` ACPI and PCI node variants. ACPI HID/UID matching and PCI `devfn` matching are the core lookup mechanisms.

## Control Flow
`efi_get_device_by_path()` loops over nodes, validates each node length against the remaining byte count, dispatches to type-specific parsers, drops the previous parent reference, advances the path pointer, and stops on end-of-instance or end-of-entire-path markers. `parse_acpi_path()` finds an ACPI device and prefers its first physical node. `parse_pci_path()` searches children of the parent device for a matching PCI devfn.

## Dependencies
The parser depends on ACPI device enumeration, PCI device model helpers, EFI device path definitions, and device reference counting.

## Integration Points
`apple-properties.c` uses this API at `fs_initcall` time to attach Apple EFI properties to devices. The Kconfig symbol `EFI_DEV_PATH_PARSER` is selected by `APPLE_PROPERTIES` and can support future EFI path consumers.

## Risks
Only a small subset of EFI device path node types is implemented. Calling too early can fail because devices may not yet be instantiated. Correct `put_device()` ownership is critical when replacing parent with child references.

## Test/Build Signals
Build requires `CONFIG_EFI_DEV_PATH_PARSER`. Runtime signals include successful Apple property assignment and parse errors returning `-EINVAL`, `-ENODEV`, or `-ENOTSUPP` for malformed or unsupported paths. Tests should include multi-instance paths and unsupported node types.
