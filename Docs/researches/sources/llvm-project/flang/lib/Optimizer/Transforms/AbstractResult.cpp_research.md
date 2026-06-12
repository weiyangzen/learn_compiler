# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/AbstractResult.cpp

## Purpose

`AbstractResult.cpp` implements the FIR `AbstractResultOpt` pass. It rewrites functions, calls, dispatches, and returns with abstract Fortran results so aggregate, sequence, box, and certain derived-type results are passed through caller-provided result storage instead of direct function returns.

## Important APIs and Data Structures

- Type helpers include `hasScalarDerivedResult()`, `getResultArgumentType()`, `getNewFunctionType()`, `getVoidPtrType()`, `getCPtrFunctionType()`, and `mustEmboxResult()`.
- Rewrite patterns include `CallConversion<fir::CallOp>`, `CallConversion<fir::DispatchOp>`, `SaveResultOpConversion`, `ReturnOpConversion`, `GPUReturnOpConversion`, and `AddrOfOpConversion`.
- `processReturnLikeOp()` rewrites function and GPU returns.
- `AbstractResultOpt` runs on functions, GPU functions, FIR globals, or recursively over module children.
- The `passResultAsBox` option controls whether sequence/record results are passed as boxes.

## Control Flow

For function-like ops with abstract results, the pass either converts builtin C pointer results to `void*` returns or inserts a leading result-storage argument and removes the result type. Return operations store or redirect the old result into that storage. Calls and dispatches must feed a `fir.save_result`; the pass turns that save buffer into the leading argument, updates direct/indirect calls, and erases the old call. Address-of operations for function pointers are recreated with the new function type and converted back to the original type to avoid rewriting all intermediate pointer traffic.

## Dependencies

The file depends on FIR builders, FIR dialect/ops/types/context, TODO diagnostics, lazy symbol tables, MLIR function and GPU dialects, dialect conversion, pass infrastructure, and LLVM type switching.

## Integration Points

`Pipelines.cpp` runs this during codegen on top-level operations and GPU module functions. It prepares FIR for ABI-compatible FIR-to-LLVM lowering, while preserving special C interoperability handling for `C_PTR`/`C_FUNPTR` and BIND(C) scalar derived results.

## Risks

Calls with abstract results must have exactly one `fir.save_result` user; unexpected IR fails conversion. Procedure pointer globals are not supported and call `TODO()`. Argument/result attributes are noted as TODO and may need shifting if semantics become relevant. Indirect calls rely on converting function pointer types at call sites. BIND(C) scalar derived results are intentionally deferred to target rewrite.

## Test and Build Signals

Build signals include generated pass availability and linkage with FIR/GPU dialect conversion. Tests should cover direct calls, indirect calls, dispatch calls, save-result erasure, boxed and unboxed result-storage arguments, returns from `func.func` and `gpu.func`, builtin C pointer returns, BIND(C) scalar derived exemptions, empty function declarations, address-of conversion, and failure diagnostics for malformed call/save-result patterns.
