# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/aarch64/fmv/unimplemented.inc

## Purpose
Provides the fallback AArch64 FMV implementation for unsupported platforms.

## Important APIs/Data Structures
Supplies the minimal initializer expected by `aarch64.c` while leaving `__aarch64_cpu_features.features` in a conservative state.

## Control Flow
No platform probing is performed; initialization is effectively a no-op.

## Dependencies
Depends only on surrounding declarations from `aarch64.c`/`aarch64.h`.

## Integration Points
Included when no supported AArch64 FMV platform branch matches.

## Risks
All optional FMV dispatch paths remain disabled, which is safe but may reduce performance. The fallback must still satisfy build-time symbol expectations.

## Test/Build Signals
Build on an otherwise unsupported AArch64 target and verify no unresolved initialization symbols.
