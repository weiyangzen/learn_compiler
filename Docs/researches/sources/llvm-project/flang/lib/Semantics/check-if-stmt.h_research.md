# Research: sources/llvm-project/flang/lib/Semantics/check-if-stmt.h

## Purpose

`check-if-stmt.h` declares the semantic checker responsible for post-parse validation of Fortran `IF` statements. In this subset the file is only an interface: it wires an `IfStmtChecker` into Flang's common `BaseChecker` visitor framework and exposes a single `Leave()` hook for `parser::IfStmt` nodes.

## Important APIs/Data Structures

- `Fortran::semantics::IfStmtChecker` derives virtually from `BaseChecker`, matching the pattern used by other semantic checker mixins.
- `IfStmtChecker(SemanticsContext &context)` stores the shared semantic diagnostics and lookup context by reference.
- `void Leave(const parser::IfStmt &)` is the only checker callback declared here. Its implementation is outside this listed file set.
- `parser::IfStmt` is forward-declared rather than pulling in the full parse tree definition.
- `SemanticsContext` is included from `flang/Semantics/semantics.h` and is the checker's only data member.

## Control Flow

During parse-tree traversal, the checker infrastructure calls `Leave(const parser::IfStmt &)` after the visitor has processed an `IF` statement's condition and contained action statement. Because this header does not define the body, all concrete validation behavior is deferred to the corresponding implementation unit. The object itself is stateless apart from the shared context reference, so there is no per-statement state initialized in the header.

## Dependencies

- Depends on `flang/Semantics/semantics.h` for `BaseChecker` and `SemanticsContext`.
- Depends on the parser namespace only via a forward declaration of `parser::IfStmt`.
- Integrated by multiple inheritance into the semantic visitor/checker composition used by Flang.

## Integration Points

The class is intended to be included by the aggregate semantic checks driver that combines many `BaseChecker` subclasses. Its `Leave()` signature is part of the parser visitor contract: matching the exact parse-tree type enables automatic dispatch without requiring manual registration in this file.

## Risks

- Since the header owns only the declaration, changes to the parse-tree type name or visitor callback signature would silently disconnect the checker at compile time.
- The virtual base relationship matters when checker classes are multiply inherited; changing it could create duplicate `BaseChecker` subobjects.
- The context is a non-null reference with object lifetime assumed to exceed the checker.

## Test/Build Signals

Build coverage should compile any target that includes the Flang semantics checker aggregation. Behavioral tests for this header's implementation would be parser/semantics tests that trigger `IF` statement diagnostics; this file itself has no directly executable behavior.
