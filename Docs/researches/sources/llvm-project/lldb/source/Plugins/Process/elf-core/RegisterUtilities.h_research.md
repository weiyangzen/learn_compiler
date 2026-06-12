# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterUtilities.h

## Purpose
Declares ELF core-note helper types and descriptor tables used to find register sets in OS- and architecture-specific core notes.

## Important APIs and Data Structures
Important data structures are `CoreNote`, wrapping `ELFNote` and note data, and `RegsetDesc`, mapping OS, architecture, and note type. It declares `getRegset`. Descriptor tables include `FPR_Desc`, AArch64 SVE/SSVE/ZA/ZT/PAuth/TLS/MTE/FPMR/GCS/POE descriptors, ARM VFP, and PowerPC VMX/VSX descriptors. It also declares NetBSD and OpenBSD note constants.

## Control flow
Architecture contexts pass parsed `CoreNote` arrays and one descriptor table to `getRegset`. The descriptor tables encode fallback behavior by ordering specific entries before broader `UnknownArch` entries.

## Dependencies
The header depends on ELF object-file types, LLDB `DataExtractor`, and LLVM ELF constants/triples.

## Integration points
`ProcessElfCore` produces `CoreNote` arrays. POSIX core register contexts consume the descriptor tables to locate optional register data. NetBSD/OpenBSD constants are also used by OS-specific note parsers.

## Risks
Note constants and descriptor ordering are correctness-critical. Adding support for a new OS or architecture requires updating these tables and the corresponding register context. The helper model returns one note per descriptor table, so multi-note register sets need custom handling elsewhere.

## Test/Build Signals
Builds should catch missing ELF constants. Core-file tests should cover every descriptor table with representative notes and absent-note cases.
