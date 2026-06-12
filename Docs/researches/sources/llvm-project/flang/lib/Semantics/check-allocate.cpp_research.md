# Research: sources/llvm-project/flang/lib/Semantics/check-allocate.cpp

## Purpose
`check-allocate.cpp` validates Fortran `ALLOCATE` statements. It checks allocation options, type compatibility, type parameters, shape and coarray rules, CUDA allocation options, definability, pure-scope `SOURCE=` restrictions, and conflicts with `STAT`/`ERRMSG` variables.

## Important APIs/data structures
`AllocateCheckerInfo` collects statement-wide option state such as type-spec, source/mold expression type/rank/shape, source locations, `STAT`/`ERRMSG` expressions, and duplicate option flags. `AllocationCheckerHelper` performs per-allocation checks using the shared info and per-object properties such as ultimate symbol, declared type, rank, corank, deferred parameters, unlimited polymorphism, and abstract type.

Public APIs are `AllocateChecker::Leave(const parser::AllocateStmt &)` and `bool AreSameAllocation(const SomeExpr *root, const SomeExpr *path)`.

## Control flow
`Leave` first calls `CheckAllocateOptions` for statement-level validation. That function checks type-spec restrictions, duplicate/illegal option combinations, `SOURCE`/`MOLD` expression type/rank/shape, coarray ultimate components, event/lock restrictions, and pure-scope copyability for `SOURCE=`.

For each allocation object, `AllocationCheckerHelper::RunChecks` verifies the name is a variable with `ALLOCATABLE` or pointer attribute, enforces required type-spec/source for deferred/unlimited/abstract cases, checks type compatibility and type parameter compatibility, validates rank and explicit shape specs, checks sourced allocation shape, invokes `WhyNotDefinable`, validates CUDA `PINNED`/`STREAM`, rejects `STAT`/`ERRMSG` aliasing with the allocated object, and delegates coarray-specific rules to `RunCoarrayRelatedChecks`.

## Dependencies
The file depends on `check-allocate.h`, `assignment.h` for pure-scope copyability, `definable.h`, evaluate fold/shape/type APIs, parser tree/tools, semantic attr/expression/tools/type APIs, and CUDA attribute helpers through semantic tools.

## Integration points
`AllocateChecker` participates in semantic traversal after expressions and symbols are resolved. It reuses assignment definability and pure-procedure restrictions, folds shape bounds through the folding context, and attaches diagnostics to declarations/source locations.

## Risks
The checker shares one `AllocateCheckerInfo` across all allocation objects in a statement, so option semantics must remain statement-wide. Type compatibility is intentionally not symmetric and has special cases for unlimited polymorphism. Shape diagnostics depend on constant folding availability. `AreSameAllocation` currently uses expression equality and notes that stronger alias analysis could be needed.

## Test/build signals
Tests should cover duplicate options, invalid `SOURCE`/`MOLD`/type-spec combinations, deferred type parameters, abstract/unlimited polymorphic allocation, type and parameter mismatches, shape/rank errors, coarray specs and cobounds, coindexed allocation objects, `STAT`/`ERRMSG` aliasing, pure `SOURCE=` pointer-component restrictions, and CUDA `PINNED`/`STREAM` behavior.
