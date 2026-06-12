# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Trampoline.h

## Purpose
`Runtime/Trampoline.h` declares builder helpers for Fortran runtime trampoline pool APIs. These support creating callable procedure values that carry a static chain, needed for nested procedures or procedure pointer scenarios.

## Important APIs/Data Structures
`genTrampolineInit` emits `_FortranATrampolineInit` and returns an opaque handle. It takes scratch storage, callee address, and static chain address. `genTrampolineAdjust` emits `_FortranATrampolineAdjust` and returns a callable function pointer. `genTrampolineFree` emits `_FortranATrampolineFree` for the handle.

## Control Flow
Lowering initializes a trampoline with target procedure and static chain, adjusts the handle to a callable pointer for use in calls or procedure values, and later frees the trampoline slot. The handle and callable pointer have distinct lifetimes and meanings.

## Dependencies
The header forward declares MLIR value/location and `fir::FirOpBuilder`. It relates to low-level LLVM trampoline intrinsics declared in `LowLevelIntrinsics.h` but uses Fortran runtime pool calls.

## Integration Points
This API integrates procedure pointer lowering, nested procedure support, and runtime-managed trampoline allocation. It may be used where direct LLVM trampoline intrinsics are unsuitable or abstracted by the runtime.

## Risks
Trampolines are ABI- and security-sensitive. Static chain address, callee address, scratch storage, and cleanup must all be correct. Failing to free handles leaks runtime trampoline resources; using an adjusted pointer after free is invalid.

## Test/Build Signals
Tests should inspect lowering for nested procedures or procedure pointers requiring trampolines, including init/adjust/free ordering. Runtime/link tests are important because trampoline support may depend on platform executable memory policies and runtime availability.
