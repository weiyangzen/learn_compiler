# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/aarch64/vdso.h

## Purpose
Maps vDSO symbol identifiers to AArch64 Linux symbol names and versions.

## Important APIs/Data Structures
It defines `vdso::symbol_name(VDSOSym)` and `vdso::symbol_version(VDSOSym)`.

## Control Flow
`symbol_name` switches on supported vDSO symbols such as `RTSigReturn`, `GetTimeOfDay`, `ClockGetTime`, `ClockGetRes`, and `GetRandom`, returning an empty string otherwise. `symbol_version` returns `LINUX_2.6.39`.

## Dependencies
It depends on `cpp::string_view` and `vdso_sym.h`.

## Integration Points
Linux vDSO resolver code uses these mappings to find fast kernel-provided routines on AArch64.

## Risks
Kernel symbol availability may vary; unsupported symbols map to empty strings. Version string must match kernel ABI expectations.

## Test/Build Signals
Tests should verify each enum mapping and that resolver code skips empty symbol names.
