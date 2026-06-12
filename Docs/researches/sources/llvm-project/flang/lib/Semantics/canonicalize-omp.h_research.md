# Research: sources/llvm-project/flang/lib/Semantics/canonicalize-omp.h

## Purpose
`canonicalize-omp.h` declares the OpenMP canonicalization entry point used by semantic setup.

## Important APIs/data structures
The exported function is `bool CanonicalizeOmp(SemanticsContext &context, parser::Program &program)`. It forward-declares `Fortran::parser::Program` and `Fortran::semantics::SemanticsContext`.

## Control flow
The header has no implementation flow. The signature shows that the pass mutates the parse tree and can inspect/update diagnostics through `SemanticsContext`.

## Dependencies
The header uses forward declarations only, which minimizes compile-time coupling for callers.

## Integration points
Semantic pipeline code includes this header before running OpenMP structure and clause checks. The implementation depends on `SemanticsContext` language options, particularly the OpenMP version.

## Risks
The declaration does not document ordering relative to DO canonicalization or OpenMP semantic validation, so callers must preserve pipeline order externally.

## Test/build signals
Compilation verifies declaration consistency. Behavioral signals come from `canonicalize-omp.cpp` tests and downstream OpenMP semantic tests.
