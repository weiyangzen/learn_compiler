# Research: sources/llvm-project/lld/test/COFF/print-search-paths.s

## Purpose
Checks `-print-search-paths` output for x64 and x86 Windows targets, including user-provided library paths and sysroot-derived SDK directories.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -print-search-paths`, `/winsysroot`, `/vctoolsversion`, `/winsdkversion`, `/libpath`, and architecture-specific library directory selection.

## Control Flow
The test assembles x64 and i686 objects, runs the linker with a synthetic sysroot, and compares printed search paths for x64 and x86 variants.

## Dependencies
Depends on LLD's MSVC installation discovery emulation, Clang resource directory probing, and Windows path formatting.

## Integration Points
Covers the user-facing diagnostic/reporting surface for the library search order used by the COFF driver.

## Risks
Path-order regressions can change which libraries resolve symbols, while architecture mismatches produce hard-to-diagnose link failures.

## Test/Build Signals
FileCheck validates ordered paths for `amd64`/`x64` and `x86` DIA, MSVC, ATL/MFC, UCRT, and UM locations.
