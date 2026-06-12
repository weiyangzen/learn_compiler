# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llvm-prettyprinters/gdb/mlir-support.cpp

## Purpose
LLVM pretty-printer regression fixture for debugger display of LLVM/MLIR data structures.

## Important APIs/Data Structures
- C/C++ functions detected: main.
- included headers: mlir/IR/BuiltinAttributes.h, mlir/IR/BuiltinTypes.h, mlir/IR/Location.h, mlir/IR/MLIRContext.h, mlir/IR/OperationSupport.h.
- configuration keys touched: result.

## Control Flow
- Runtime control starts in the detected function bodies, usually main or a small helper called by main, to create a predictable debug trace.

## Dependencies
- includes mlir/IR/BuiltinAttributes.h
- includes mlir/IR/BuiltinTypes.h
- includes mlir/IR/Location.h
- includes mlir/IR/MLIRContext.h
- includes mlir/IR/OperationSupport.h

## Integration Points
- Integrated with debugger pretty-printer tests and CMake/lit configuration for LLVM support display.

## Risks
- Pretty-printer expectations can become stale when LLVM/MLIR container internals change.

## Test/Build Signals
- No explicit RUN line in this file; it is validated through parent lit configuration or a companion harness.
