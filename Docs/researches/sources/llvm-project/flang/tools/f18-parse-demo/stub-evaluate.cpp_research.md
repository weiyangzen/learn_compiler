# Research: sources/llvm-project/flang/tools/f18-parse-demo/stub-evaluate.cpp

## Purpose
Provides minimal evaluator symbol definitions so `f18-parse-demo` can link without the full Fortran evaluate library.

## Important APIs/Data Structures
Defines placeholder wrapper structs in `Fortran::evaluate` and no-op deleter functions for `GenericExprWrapper`, `GenericAssignmentWrapper`, and `ProcedureRef`.

## Control Flow
There is no runtime algorithm; the file satisfies link-time references from parser data structures that carry opaque evaluate-owned pointers.

## Dependencies
Depends only on matching evaluator declarations expected by parser headers. It intentionally avoids the real evaluate implementation.

## Integration Points
Integrated only into the `f18-parse-demo` target. It keeps that tool lightweight and parser-focused.

## Risks
Risk is ABI/API drift: if evaluator wrapper declarations change, these stubs can become invalid or mask missing real functionality.

## Test/Build Signals
Build signal is `f18-parse-demo` linking. Behavioral signal is that parser-only features work while semantic/evaluate-dependent features remain out of scope.
