# Research: sources/llvm-project/lld/test/COFF/print-search-paths-arm64.s

## Purpose
Verifies `-print-search-paths` output for ARM64 and ARM64EC Windows targets with a synthetic Windows sysroot.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -print-search-paths`, `-winsysroot`, `-vctoolsversion`, `-winsdkversion`, `-libpath`, `-machine:arm64ec`, and ARM64 library path selection.

## Control Flow
The test assembles ARM64 and ARM64EC objects, invokes the linker in DLL/no-entry mode with custom SDK/toolset versions, and checks the ordered library search path list.

## Dependencies
Depends on target machine detection, Clang resource directory discovery, Windows SDK path synthesis, and FileCheck path separators.

## Integration Points
Documents how LLD composes user, resource, DIA SDK, MSVC, ATL/MFC, UCRT, and UM library directories for ARM64-class targets.

## Risks
Wrong ordering or architecture suffixes can make the linker pick incompatible libraries or make diagnostics misleading.

## Test/Build Signals
The output must list `(cwd)`, `custom-dir`, Clang library paths, DIA SDK `arm64`, MSVC `arm64`, and Windows Kit `arm64` paths in order.
