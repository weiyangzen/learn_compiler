# Research: sources/linux/include/linux/pe.h

## Purpose
Provides Linux definitions for parsing and producing PE/COFF and EFI-stub image metadata, including DOS headers, PE headers, optional headers, section headers, relocation records, and Authenticode certificate records.

## Important APIs/Data Structures
The file defines EFI-stub version and Linux PE magic constants, image signatures, optional-header magic values, machine identifiers, file flags, subsystem values, DLL characteristics, extended characteristics, section flags, and debug types. C layouts include `mz_hdr`, `mz_reloc`, `pe_hdr`, `pe32_opt_hdr`, `pe32plus_opt_hdr`, `data_dirent`, `data_directory`, `section_header`, architecture-specific COFF relocation enums, `coff_reloc`, and `win_certificate`.

## Control Flow
There are no executable helpers. Consumers read binary headers in order: DOS/MZ header, PE header at `peaddr`, optional header, data directories, sections, relocations, and optional certificate/debug data. Separate 32-bit and 64-bit optional headers avoid unsafe union assumptions.

## Dependencies
The header includes `linux/types.h` and is excluded from C structure declarations under `__ASSEMBLY__`.

## Integration Points
EFI boot, kernel image tooling, module or signing utilities, and architecture boot code use these definitions to inspect or emit PE/COFF-compatible Linux images.

## Risks
Binary structure packing and field order must match PE/COFF layout. `mz_hdr` contains duplicate `reserved0` field declarations in this snapshot, which would be a C compile error if compiled as-is. Constant aliases and overlapping flag values require context-aware interpretation.

## Test/Build Signals
Compile coverage is important for the C structs. Functional validation should parse known PE32 and PE32+ EFI images, verify section flags and data directory offsets, and check certificate table handling.
