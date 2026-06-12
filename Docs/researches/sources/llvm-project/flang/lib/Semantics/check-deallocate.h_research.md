# Research: sources/llvm-project/flang/lib/Semantics/check-deallocate.h

## Purpose

Declares the semantic checker for Fortran `DEALLOCATE` statements. The checker validates deallocation objects, `STAT`/`ERRMSG` options, definability, pointer/allocatable attributes, and aliasing between deallocated objects and status variables.

## Important APIs/data structures

- `DeallocateChecker` derives virtually from `BaseChecker`.
- `Leave(const parser::DeallocateStmt &)` is the single visitor hook.
- `SemanticsContext &context_` provides diagnostics, scope lookup, and semantic side effects.

## Control flow

The header defines only the visitor shape. The semantic walk invokes `Leave` once a `DEALLOCATE` statement and its expressions have been analyzed.

## Dependencies

The header includes `flang/Semantics/semantics.h` and forward-declares `parser::DeallocateStmt`.

## Integration points

`DeallocateChecker` plugs into the same visitor framework as allocation, coarray, and DATA checkers. Its implementation shares allocation helper logic for deferred-length character warnings and allocation identity comparisons.

## Risks

The exposed API is small, so the main integration risk is missing visitor registration. If `Leave(DeallocateStmt)` is not run after expression analysis, invalid non-allocatable or undefinable deallocation targets will not be caught.

## Test/build signals

Build signals are successful linkage with `check-deallocate.cpp`. Tests should cover duplicate `STAT`/`ERRMSG`, invalid deallocate targets, undefinable targets, coindexed components, and status/message variables that are the same allocation as a deallocated object.
