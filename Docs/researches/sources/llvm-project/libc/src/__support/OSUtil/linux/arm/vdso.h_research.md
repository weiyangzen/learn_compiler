# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/arm/vdso.h

## Purpose
Maps vDSO symbol identifiers to ARM Linux symbol names and versions.

## Important APIs/Data Structures
It defines `vdso::symbol_name(VDSOSym)` and `vdso::symbol_version(VDSOSym)`.

## Control Flow
`symbol_name` maps clock/time symbols to `__vdso_*` names, including `ClockGetTime64`, and returns an empty string for unsupported symbols. `symbol_version` returns `LINUX_2.6`.

## Dependencies
It depends on `cpp::string_view` and `vdso_sym.h`.

## Integration Points
Linux vDSO lookup uses this file for ARM-specific symbol resolution.

## Risks
Not all kernels expose all listed vDSO symbols. Empty strings must be handled by resolver code. Version differs from AArch64 and must remain architecture-specific.

## Test/Build Signals
Tests should validate enum-to-name mappings and resolver behavior when a symbol name is empty.
