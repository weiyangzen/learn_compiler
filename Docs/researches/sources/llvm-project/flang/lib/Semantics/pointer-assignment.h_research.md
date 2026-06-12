# Research: sources/llvm-project/flang/lib/Semantics/pointer-assignment.h

## Purpose

`pointer-assignment.h` declares the semantic validation API for Fortran pointer assignment and pointer target initialization. It provides overloads for already-characterized assignments, expression pairs, dummy data object association, structure constructor pointer components, and static initialization targets.

## Important APIs/Data Structures

- `CheckPointerAssignment(SemanticsContext &, const evaluate::Assignment &, const Scope &)` validates a full evaluated assignment, including any bounds specs or bounds remapping stored in the assignment.
- `CheckPointerAssignment(SemanticsContext &, const SomeExpr &lhs, const SomeExpr &rhs, const Scope &, bool isBoundsRemapping, bool isAssumedRank)` validates explicit LHS/RHS expressions when caller already knows assignment mode flags.
- `CheckPointerAssignment(SemanticsContext &, parser::CharBlock source, const std::string &description, const DummyDataObject &, const SomeExpr &rhs, const Scope &, bool isAssumedRank, bool IsPointerActualArgument)` validates association of a dummy data object with an actual RHS.
- `CheckStructConstructorPointerComponent` validates pointer component association in structure constructors.
- `CheckInitialDataPointerTarget` validates whether an initializer expression is a legal initial data target for a pointer designator.

## Control Flow

The header exposes only free functions. Callers choose the overload matching the semantic stage: assignment statement, declaration/component expression, dummy argument association, or initialization. All functions return `bool`, where `false` means a diagnostic or rejecting condition was encountered by the implementation.

## Dependencies

The API depends on `SomeExpr` and `evaluate::Assignment` from expression evaluation, `parser::CharBlock` for source locations, semantic `Type`/`Scope` declarations, `SemanticsContext`, `Symbol`, and `evaluate::characteristics::DummyDataObject`. It keeps implementation details such as `PointerAssignmentChecker` private to the `.cpp`.

## Integration Points

- Assignment checking can pass the evaluated assignment directly.
- Declaration and initialization checking can pass expression pairs and mode flags.
- Procedure call checking can use the `DummyDataObject` overload to validate pointer dummy argument rules without having a real LHS symbol.
- Structure constructor analysis can validate component-specific pointer rules by passing the component symbol.

## Risks

- The overloads encode important semantic mode flags in positional booleans. Callers must pass `isBoundsRemapping`, `isAssumedRank`, and pointer-actual status correctly.
- The API returns only success/failure; detailed cause is emitted through `SemanticsContext` diagnostics, so callers should not suppress or duplicate diagnostics without care.
- Because `SomeExpr` is already analyzed expression state, callers must ensure expression analysis and symbol resolution have occurred before invoking these checks.

## Test/Build Signals

Build signals include caller signature mismatches in assignment, declaration, call, data initialization, and expression analysis code. Behavioral tests should exercise each overload separately so mode-specific paths are covered: assignment statements with remapping, pointer dummy arguments, structure constructor pointer components, and initial data pointer targets.
