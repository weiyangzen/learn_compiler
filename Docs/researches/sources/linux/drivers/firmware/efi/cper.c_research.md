# Research: sources/linux/drivers/firmware/efi/cper.c

## Purpose
This file is the generic UEFI CPER decoder and validator. It formats CPER severity, bitfields, generic processor, memory, PCIe, firmware, CXL protocol, and timestamp data, validates GHES generic status buffers, and dispatches architecture-specific processor sections to ARM or x86 helpers.

## Important APIs/Data Structures
Exported APIs include `cper_next_record_id()`, `cper_severity_str()`, `cper_bits_to_str()`, `cper_mem_err_type_str()`, `cper_mem_err_status_str()`, `cper_mem_err_location()`, `cper_dimm_err_location()`, `cper_mem_err_pack()`, `cper_estatus_print()`, `cper_estatus_check_header()`, and `cper_estatus_check()`. Core data structures are ACPI HEST generic status/data records and CPER section payload structs.

## Control Flow
`cper_estatus_print()` prints overall severity and iterates sections with `apei_estatus_for_each_section()`. `cper_estatus_print_section()` prints FRU/timestamp metadata, switches on section GUID, and delegates to specialized printers for processor, memory, PCIe, firmware reference, or CXL protocol sections. Validation routines verify header sizes, raw-data offsets, per-section record sizes, and exact data length consumption.

## Dependencies
Dependencies include ACPI/GHES, Linux CPER definitions, PCIe AER structures, RAS tracing, DMI DIMM lookup, CXL event definitions, bitmap helpers, BCD conversion, and optional architecture-specific CPER decoders.

## Integration Points
APEI/GHES error handling calls this decoder for firmware error records. `dmi_memdev_name()` enriches memory errors with DIMM location. `cper_cxl.c` handles CXL protocol sections. ARM and x86 files provide processor-specific details under their config gates.

## Risks
CPER data is firmware-controlled and may be truncated, oversized, or internally inconsistent. Old UEFI memory-error structures have different validation bits. Unknown sections fall back to hex dumps, which is useful but can be noisy. Some CXL event section GUIDs are intentionally ignored here because other CXL paths handle them.

## Test/Build Signals
Build requires `CONFIG_UEFI_CPER`; optional sections depend on `CONFIG_UEFI_CPER_ARM`, `CONFIG_UEFI_CPER_X86`, and CXL headers. Runtime signals are GHES/APEI logs with decoded sections, correct validation failures on malformed buffers, and RAS trace strings for packed memory errors.
