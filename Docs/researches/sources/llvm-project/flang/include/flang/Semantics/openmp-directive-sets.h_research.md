# Research: sources/llvm-project/flang/include/flang/Semantics/openmp-directive-sets.h

## Purpose
Defines reusable `OmpDirectiveSet` constants for classifying OpenMP directives during Flang semantic checks. The sets describe standalone directives, compound directive participation, loop/block/worksharing/task-generating categories, allowed parent contexts, disallowed nesting contexts, and directives that can be erased by `-fopenmp-simd`.

## Important APIs/Data Structures
The file aliases `Fortran::common::EnumSet<llvm::omp::Directive, llvm::omp::Directive_enumSize>` as `OmpDirectiveSet`. It exports namespace-scope constants such as `topDistributeSet`, `allDoSet`, `allParallelSet`, `allTeamsSet`, `compositeConstructSet`, `blockConstructSet`, `loopConstructSet`, `nestedBarrierErrSet`, and `simpleStandaloneNonSimdOnlySet`.

## Control Flow
There is no runtime control flow. The header builds constant sets through initializer lists and `EnumSet` union/intersection operators, so later semantic code can perform membership checks without repeating directive lists.

## Dependencies
Depends on `flang/Common/enum-set.h` and `llvm/Frontend/OpenMP/OMPConstants.h`. It is placed in `llvm::omp`, not `Fortran::semantics`, to sit beside LLVM OpenMP directive enumerators.

## Integration Points
Used by OpenMP semantic validators that need to identify directive families, composite constructs, nested-construct restrictions, loop transformations, worksharing constructs, and SIMD-only erasure behavior.

## Risks
The primary risk is drift from LLVM OpenMP directive definitions or the OpenMP specification. Missing a new compound directive from one set can cause false diagnostics or missed diagnostics. The static constants also live in a header, so changes affect every translation unit that includes it.

## Test/Build Signals
Build coverage comes from any OpenMP semantic source including this header. Behavioral signals should come from Flang OpenMP semantic tests for nested constructs, composite constructs, loop transformations, `cancel`, `ordered`, `teams`, and `-fopenmp-simd` handling.
