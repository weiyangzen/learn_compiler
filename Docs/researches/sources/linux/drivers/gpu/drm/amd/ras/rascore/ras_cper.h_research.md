# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_cper.h

## Purpose
`ras_cper.h` declares the packed CPER record ABI used by `ras_cper.c` to serialize RAS log records. It defines GUID creation, notification/section GUID constants, CPER type/severity enums, ACA register indices, packed record structures, layout size macros, and the `ras_cper_generate_cper()` prototype.

## Important APIs/Data Structures
Important structures include `ras_cper_guid`, `ras_cper_timestamp`, `cper_section_hdr`, `cper_section_descriptor`, `runtime_hdr`, `runtime_descriptor`, `runtime_error_reg`, `cper_section_runtime`, `crashdump_hdr`, `crashdump_fatal`, `cper_section_fatal`, and `ras_cper_fatal_record`. Important enums are `ras_cper_type`, `ras_cper_severity`, and `ras_cper_aca_reg`.

## Control Flow
The header has no runtime flow, but its offset macros (`RAS_SEC_DESC_OFFSET`, `RAS_NONSTD_SEC_OFFSET`, and related lengths) define how the implementation walks a single flat buffer.

## Dependencies
It relies on fixed-width integer types and forward declarations for `ras_core_context` and `ras_log_info`. Consumers need compatible packing rules because structures are emitted directly as binary.

## Integration Points
`ras_cper.c` is the direct consumer. `ras_log_ring.h` provides input trace types whose ACA register arrays are copied into the CPER structures.

## Risks
The length macros reference names such as `struct cper_sec_desc`, `struct cper_sec_crashdump_boot`, `struct cper_sec_crashdump_fatal`, and `struct cper_sec_nonstd_err`, while this header defines `cper_section_descriptor`, `cper_section_boot`, `cper_section_fatal`, and `cper_section_runtime`. Unless those aliases exist elsewhere through included headers, this is a compile-time failure. Packed binary layout also makes field changes ABI-sensitive.

## Test/Build Signals
A compile of any file using `RAS_SEC_DESC_LEN` or related macros should immediately expose structure-name mismatches. ABI tests should assert expected sizes, offsets, and GUID byte order.
