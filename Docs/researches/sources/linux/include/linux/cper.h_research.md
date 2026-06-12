# Research: sources/linux/include/linux/cper.h

## Purpose
This header defines Linux's UEFI Common Platform Error Record interface. It captures CPER record and section layouts, GUID constants, severity and validity flags, and helper APIs used to validate, print, pack, and unpack firmware-reported hardware errors.

## Important APIs/data structures
The main packed structures are `struct cper_record_header`, `struct cper_section_descriptor`, processor sections for generic, IA, and ARM errors, memory error sections, `struct cper_mem_err_compact`, PCIe sections, and firmware error references. Macros define CPER signatures, revisions, severities, notification GUIDs, section GUIDs, validation bits, and ARM/memory/PCIe field encodings. Exported helpers include `cper_next_record_id()`, `cper_severity_str()`, memory error string/location helpers, `cper_estatus_check*()`, and CXL protocol error printing.

## Control flow
The header itself has no runtime state machine, but it defines the expected parsing flow: validate a generic ACPI error status header, walk CPER section descriptors, decode packed section payloads by `section_type`, and format or compact the resulting error data. `cper_get_mem_extension()` conditionally derives extended row bits only when the corresponding validity bit is present.

## Dependencies
It depends on `linux/uuid.h` for `guid_t` and `GUID_INIT`, and `linux/trace_seq.h` for trace formatting. It forward-declares ACPI HEST and CXL protocol error structures to avoid forcing full subsystem includes.

## Integration points
The file integrates firmware-first RAS handling, EDAC/memory error reporting, PCIe/AER reporting, ARM and x86 machine-check decoding, tracing, and CXL CPER sections. The byte-packed structs are ABI-facing because firmware provides the raw records.

## Risks
Packing, field widths, revision constants, and validity-bit handling are critical; a mismatch can corrupt decoding of firmware data. Callers must not read optional fields unless their validity bits are set. GUID constants are integration keys, so accidental changes break section dispatch.

## Test/build signals
Build coverage comes from ACPI/APEI, EDAC, PCIe AER, CXL, and architecture RAS configurations that include CPER parsing. Useful tests validate malformed status records, optional memory fields, CPER printing, and byte layout compatibility with UEFI records.
