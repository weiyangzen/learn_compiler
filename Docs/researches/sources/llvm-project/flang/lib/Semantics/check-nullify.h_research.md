# Research: sources/llvm-project/flang/lib/Semantics/check-nullify.h

## Purpose

`check-nullify.h` declares `NullifyChecker`, the semantic visitor for Fortran `NULLIFY` statements. It exposes a single leave hook that validates whether each pointer object in a `NULLIFY` statement can receive pointer-definition status.

## Important APIs/Data Structures

- `NullifyChecker : public virtual BaseChecker` follows the checker-mixin pattern.
- `NullifyChecker(SemanticsContext &context)` stores semantic state and diagnostics by reference.
- `void Leave(const parser::NullifyStmt &)` is the sole parse-tree callback declared here.
- `parser::NullifyStmt` is forward-declared to keep the header light.
- `SemanticsContext &context_` is the only data member.

## Control Flow

The semantic visitor calls `Leave()` after a `NULLIFY` statement's pointer-object list has been parsed, analyzed, and resolved. The header does not define the checks, but its interface indicates statement-level validation rather than per-child stateful traversal.

## Dependencies

- Includes `flang/Semantics/semantics.h` for `BaseChecker` and `SemanticsContext`.
- Forward-declares `parser::NullifyStmt` instead of depending on the full parse tree.
- The implementation depends on definability, expression analysis, parser messages, and semantic tools.

## Integration Points

`NullifyChecker` integrates through visitor overload dispatch in the semantic checker composition. It relies on parser nodes and symbols having enough analysis data by statement exit to decide whether a pointer object is definable for pointer-definition purposes.

## Risks

- As an interface-only file, its main risk is signature drift with the implementation or parser node type.
- The checker assumes the context remains alive for the checker lifetime.
- Because the header exposes only statement-level validation, any future need for per-object enter/leave state would require interface expansion.

## Test/Build Signals

Compilation of the semantics checker validates the declaration/definition linkage. Behavioral tests should cover legal and illegal `NULLIFY` pointer objects, including names and structure components that are not definable for pointer definition.
