# Research: sources/linux/include/xen/interface/hvm/start_info.h

## Purpose
This header defines the x86 HVM/PVH start-of-day information block passed to guests, including boot modules, command line, ACPI RSDP, and optional memory map data.

## Important APIs/Data Structures
`XEN_HVM_START_MAGIC_VALUE` identifies the structure. Memory map types are `XEN_HVM_MEMMAP_TYPE_*` and match ACPI address range classes. `struct hvm_start_info` carries magic, version, flags, module count, module-list physical address, command-line physical address, RSDP physical address, and version-1 memory-map fields. `struct hvm_modlist_entry` describes modules, and `struct hvm_memmap_table_entry` describes memory regions.

## Control Flow
At guest entry, boot code receives a physical pointer to `hvm_start_info`, validates `magic`, checks `version`, then conditionally consumes module, command-line, RSDP, and memory-map fields. Zero address fields mean absent data, and version 1 guests must check `memmap_entries` before reading the memory map.

## Dependencies
The header relies on fixed-width integer types. It is architecture-specific to x86 HVM/PVH startup and assumes little-endian 64-bit address and size fields.

## Integration Points
It integrates with PVH/HVM boot loaders, kernel early boot, ACPI discovery, initrd/module loading, and physical memory discovery. `XENFEAT_linux_rsdp_unrestricted` affects where Linux can accept the RSDP.

## Risks
Boot code must not dereference address zero as a valid table. Version handling is critical because memory-map fields are only present in version 1 and newer. Incorrect endian, physical-address, or below-4GiB assumptions can break early boot before diagnostics are available.

## Test/Build Signals
Compile-time signals are struct layout stability. Runtime signals are successful PVH/HVM boot with and without modules, command line, RSDP, and memory-map entries, including older version-0 start-info compatibility.
