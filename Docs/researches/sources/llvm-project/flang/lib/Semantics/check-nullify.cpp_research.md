# Research: sources/llvm-project/flang/lib/Semantics/check-nullify.cpp

## Purpose

`check-nullify.cpp` implements validation for `NULLIFY` statements. It ensures each pointer object is definable under pointer-definition rules and emits diagnostics explaining why an object cannot appear in `NULLIFY`.

## Important APIs/Data Structures

- `NullifyChecker::Leave(const parser::NullifyStmt &)` is the main implementation.
- `parser::NullifyStmt::v` is the list of `parser::PointerObject` entries to validate.
- `parser::PointerObject` variants handled here are `parser::Name` and `parser::StructureComponent`.
- `WhyNotDefinable()` performs the core semantic check using `DefinabilityFlags{DefinabilityFlag::PointerDefinition}`.
- `GetExpr(context_, pointerObject)` provides analyzed expressions for structure-component cases.
- `SemanticsContext::FindScope()` supplies the current scope for definability decisions.

## Control Flow

The checker first asserts a current source location and finds the corresponding scope. It then visits each pointer object. For a simple name, it checks the resolved symbol with pointer-definition definability rules. For a structure component, it obtains the component source and the analyzed expression for the full pointer object, then applies the same pointer-definition rule to that expression. If `WhyNotDefinable()` returns a reason, the checker emits a primary `NULLIFY` diagnostic and attaches the reason with `Because` severity.

The file explicitly documents but does not implement the Fortran restriction that one pointer object in the same `NULLIFY` statement must not depend on another's value, bounds, or association status.

## Dependencies

- Includes `check-nullify.h`.
- Uses `definable.h` for `WhyNotDefinable()` and definability flags.
- Uses evaluator expression APIs and semantic expression helpers for analyzed pointer-object expressions.
- Uses parser message and parse-tree definitions for diagnostics and node traversal.
- Uses semantic tools for symbol and source utilities.

## Integration Points

This checker depends on prior name and expression resolution: simple names need symbols, and structure components need analyzed expressions. Its diagnostics integrate with the common message system by attaching explanatory definability messages. It shares the same definability engine used by assignment, I/O, and other contexts but supplies the specific `PointerDefinition` rule.

## Risks

- The dependency restriction among pointer objects in the same `NULLIFY` is intentionally skipped, so some invalid programs may pass this checker.
- For structure components, missing analyzed expressions result in no local diagnostic here; earlier analysis must report expression errors.
- Diagnostics format the source text as the object name, which is concise but depends on accurate source ranges.

## Test/Build Signals

Tests should cover `NULLIFY` of non-pointers, protected or otherwise undefinable pointers, structure pointer components, and cases where the attached `Because` reason explains the rejection. A known gap is same-statement dependency checking, which should not be expected from this implementation.
