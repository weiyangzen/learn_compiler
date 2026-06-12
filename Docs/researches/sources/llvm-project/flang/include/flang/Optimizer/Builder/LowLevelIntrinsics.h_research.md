# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/LowLevelIntrinsics.h

## Purpose
`LowLevelIntrinsics.h` declares factory accessors for low-level C library and LLVM intrinsic function declarations needed by FIR lowering. It isolates symbol lookup/creation for routines that are not Fortran runtime APIs but are needed to implement allocation, floating-point environment, rounding mode, and trampolines.

## Important APIs/Data Structures
The API consists of `fir::factory` functions returning `mlir::func::FuncOp`: `getRealloc`, `getLlvmGetRounding`, `getLlvmSetRounding`, `getLlvmInitTrampoline`, `getLlvmAdjustTrampoline`, and fenv functions `getFeclearexcept`, `getFedisableexcept`, `getFeenableexcept`, `getFegetexcept`, `getFeraiseexcept`, and `getFetestexcept`.

## Control Flow
Callers request a function declaration through one of the getters. The implementation is expected to find an existing symbol in the current module or create a declaration with the correct signature and linkage, then return the `FuncOp` so the caller can emit a `func.call` or dialect-specific call sequence.

## Dependencies
This header forward declares `mlir::func::FuncOp` and `fir::FirOpBuilder`. It intentionally avoids including the heavier runtime builder templates, keeping this surface narrow.

## Integration Points
`FIRBuilder`, exception lowering, IEEE intrinsic lowering, allocation helpers, and trampoline support can use these functions when direct LLVM/libc symbols are required. It complements `Runtime/RTBuilder.h`, which models Fortran runtime functions rather than platform/library intrinsics.

## Risks
These declarations are ABI- and target-sensitive. Incorrect signatures for fenv or LLVM intrinsics can break codegen or linking. Rounding and exception functions may not be uniformly available on all platforms. Trampoline support must agree with LLVM lowering expectations and executable-memory constraints.

## Test/Build Signals
Tests should verify emitted module declarations and calls for IEEE exception intrinsics, rounding mode operations, realloc-based allocation paths, and procedure trampoline lowering. Link/build tests on multiple platforms are important because the header names external symbols whose availability varies.
