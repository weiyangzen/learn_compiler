# Research: sources/llvm-project/flang/lib/Semantics/check-if-stmt.cpp

## Purpose

`check-if-stmt.cpp` implements the semantic constraint that a single-line `IF` statement's action statement cannot itself be another single-line `IF` statement. The diagnostic corresponds to the local comment for C1143.

## Important APIs and Data Structures

- `IfStmtChecker::Leave(const parser::IfStmt &)` is the only implemented function in this file.
- `parser::IfStmt` stores its condition and action statement tuple in `ifStmt.t`.
- The action is retrieved as `parser::UnlabeledStatement<parser::ActionStmt>`.
- The implementation checks `body.statement.u` for `common::Indirection<parser::IfStmt>`.
- Diagnostics are emitted through `context_.Say()` using the action statement source.

## Control Flow

When traversal leaves an `IfStmt`, the checker extracts the unlabeled action statement. If that action statement variant holds an indirection to another `parser::IfStmt`, it emits an error at the nested action source: `IF statement is not allowed in IF statement`. Otherwise the function returns without diagnostics.

## Dependencies

- Includes local `check-if-stmt.h` for the checker declaration and context member.
- Includes parser message and parse-tree headers for diagnostics and node access.
- Includes `flang/Semantics/tools.h`, though this implementation only directly needs semantic context behavior available through the checker.
- Uses `std::holds_alternative` and Flang's `common::Indirection` parse-tree wrapper.

## Integration Points

- Runs as part of semantic parse-tree checker traversal after parsing has identified single-line IF action statements.
- Relies on parser representation distinguishing nested single-line `IF` as an `ActionStmt` alternative.
- Emits diagnostics through the shared `SemanticsContext`, so errors are collected with the rest of semantic checking.

## Risks

- The check is intentionally narrow: it targets nested single-line IF action statements, not block `IF` constructs.
- If parser variants for `ActionStmt` change, the `holds_alternative` test must be updated or the constraint may silently stop firing.
- Source location quality depends on `body.source` pointing at the nested action statement.

## Test/Build Signals

- Build signal: compile failures would most likely indicate parse-tree tuple or variant layout changes.
- Semantic tests should include `IF (cond) IF (other) action` and confirm it errors at the nested action source.
- Negative tests should include `IF (cond) action` and block `IF` constructs to confirm no false positives.
