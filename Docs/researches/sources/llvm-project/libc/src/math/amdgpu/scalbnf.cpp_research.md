# Research: sources/llvm-project/libc/src/math/amdgpu/scalbnf.cpp

## Purpose
This source file defines the `scalbnf` entrypoint as a target-facing wrapper around `__builtin_amdgcn_ldexpf`. It supplies the compiled math entrypoint for the source header included at the top of the file.

## Important APIs/Data Structures
- `LLVM_LIBC_FUNCTION(float, scalbnf, (float x, int y))` exports the entrypoint with LLVM libc's symbol macro.
- Return type: `float`; parameters: `float x, int y`.
- The implementation uses compiler builtin; no persistent data structures are declared in this file.

## Control Flow
The function enters through `scalbnf`, evaluates `__builtin_amdgcn_ldexpf(x, y)`, and returns that value without additional branching or local state.

## Dependencies
- `src/math/scalbnf.h`
- `src/__support/common.h`
- `src/__support/macros/config.h`

## Integration Points
The included `src/math/...` header provides the canonical declaration, while `src/__support/common.h` supplies `LLVM_LIBC_FUNCTION`. The file is intended to be selected by libc's build as the implementation object for this math symbol.

## Risks
- The behavior depends on `__builtin_amdgcn_ldexpf` availability and semantics for the target compiler/backend.

## Test/Build Signals
Build signals include successful compilation for the selected target and resolution of the `LLVM_LIBC_FUNCTION` macro. Runtime tests should compare ordinary values, signed zeros, infinities, NaNs, and domain-sensitive cases against the expected math contract for `scalbnf`.
