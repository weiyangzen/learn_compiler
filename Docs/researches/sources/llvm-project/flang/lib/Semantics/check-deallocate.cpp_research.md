# Research: sources/llvm-project/flang/lib/Semantics/check-deallocate.cpp

## Purpose

Implements semantic checks for `DEALLOCATE` statements. It validates statement options, ensures every deallocation object is a variable with `ALLOCATABLE` or `POINTER` semantics, enforces definability and deallocatability, rejects coindexed structure components, and prevents `STAT` or `ERRMSG` variables from being the same allocation as an object being deallocated.

## Important APIs/data structures

- `DeallocateChecker::Leave(const parser::DeallocateStmt &)` performs all checks.
- `parser::StatOrErrmsg`, `parser::StatVariable`, and `parser::MsgVariable` represent deallocation options.
- `parser::AllocateObject` is reused by the parser for deallocation object syntax and can hold a simple `Name` or `StructureComponent`.
- Helper calls include `GetExpr`, `WarnOnDeferredLengthCharacterScalar`, `IsVariableName`, `IsAllocatableOrObjectPointer`, `WhyNotDefinable`, `evaluate::ExtractCoarrayRef`, `AreSameAllocation`, and `context_.CheckIndexVarRedefine`.

## Control flow

The checker first scans the statement option list. It records whether `STAT` and `ERRMSG` have appeared, diagnoses duplicates, captures their expressions and source locations, and warns about deferred-length character scalar `ERRMSG` variables.

It then iterates each deallocation object. For simple names, it resolves the ultimate symbol, skips already-errored symbols, validates variable-name syntax, requires allocatable or pointer attributes, runs one definability check for pointer/allocatable definition and potential deallocation, runs another for the dynamic object's deallocatability with event/lock/notify allowance, and records index-variable redefinition. For structure components, it only proceeds if expression analysis succeeded; then it requires an allocatable or pointer component, runs analogous expression-level definability/deallocatability checks, and rejects coindexed components.

After each object is analyzed, it compares the object's allocation with the captured `STAT` and `ERRMSG` expressions and emits diagnostics if either status variable is also being deallocated.

## Dependencies

The file depends on `check-allocate.h` for allocation helper routines, `definable.h` for definability diagnostics, evaluate type and coarray-ref utilities, parser messages/parse-tree nodes, semantic expression accessors, and semantic tools.

## Integration points

`DEALLOCATE` checking shares parser structures and helper semantics with allocation checking. It uses `WhyNotDefinable` to align with assignment/pointer/deallocation definability rules, and it uses `AreSameAllocation` so status variables cannot alias deallocated storage in a way that would make runtime reporting unsafe.

## Risks

The name and structure-component paths are similar but not identical; future rules must be applied to both when appropriate. The checker trusts expression analysis for structure components and avoids piling on when it failed. Definability flags are subtle: one check validates the pointer/allocatable entity, while the second validates the dynamic object. Changing flags may affect event, lock, notify, pointer, or allocatable deallocation diagnostics.

## Test/build signals

Tests should cover duplicate `STAT` and `ERRMSG`, invalid non-variable names, non-allocatable/non-pointer objects, undefinable allocatables and pointers, undeallocatable event/lock/notify-related objects, deallocating structure components, coindexed component rejection, `ERRMSG` deferred-length warnings, and aliasing between deallocated objects and `STAT` or `ERRMSG`. Build signals require successful linkage with allocation helpers and definability checking.
