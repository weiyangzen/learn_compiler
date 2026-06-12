# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/RTBuilder.h

## Purpose
`Runtime/RTBuilder.h` provides the compile-time machinery that maps C/C++ Fortran runtime function signatures to MLIR `FunctionType`s and creates or retrieves corresponding `func.func` declarations. It is the generic runtime ABI modeling layer used by the narrower runtime-call builder headers.

## Important APIs/Data Structures
Core types are `TypeBuilderFunc`, `FuncTypeBuilderFunc`, `getModel<T>()` specializations, `RuntimeTableKey`, `RuntimeIdentifier`, `RuntimeTableEntry`, and macros such as `mkRTKey`/`FirmkKey` that turn runtime symbols into typed table entries. `getRuntimeFunc` and `getIORuntimeFunc` retrieve or create MLIR function declarations. `createArguments` converts provided operands to the runtime function input types using `createConvertWithVolatileCast`. The file contains many `getModel` specializations for integer, floating, complex-by-reference, pointer, descriptor, derived type, IO, and reduction callback types.

## Control Flow
Runtime builder implementations instantiate a table entry for a runtime symbol, call `getRuntimeFunc` to find or create the declaration in the current module, use the generated function type to convert call operands with `createArguments`, and then emit the actual call. Signature generation is constexpr-driven from C++ declarations where possible.

## Dependencies
The header includes FIRBuilder, FIR dialect/type headers, runtime IO and reduction headers, Flang integer support, MLIR builtin types/context, and LLVM utilities. It also has platform-specific handling for `pid_t` on MSVC.

## Integration Points
All runtime-call builder `.cpp` files typically use this header to avoid hand-written MLIR signatures. It is the bridge between Flang runtime C++ APIs and FIR/MLIR call operations, including IO runtime declarations.

## Risks
The header explicitly notes a cross-compilation risk: many type models use host `sizeof`, assuming build host equals target. ABI-sensitive types such as `long double`, complex callbacks, function pointers, descriptors, and reduction operations require exact modeling. Macro-based symbol encoding is limited to fixed string lengths and can fail unclearly if runtime names/signatures drift.

## Test/Build Signals
Build failures usually appear as template specialization or signature mismatches when runtime APIs change. Tests should inspect generated runtime declarations for representative scalar, descriptor, IO, complex, and reduction functions. Cross-platform and cross-compilation testing is especially valuable because host-size assumptions can produce wrong MLIR signatures.
