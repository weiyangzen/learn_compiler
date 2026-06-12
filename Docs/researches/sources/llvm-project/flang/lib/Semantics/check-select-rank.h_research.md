# Research: sources/llvm-project/flang/lib/Semantics/check-select-rank.h

## Purpose
This header declares the semantic checker for `SELECT RANK` constructs. It provides the traversal entry point and a private selector-expression helper used by the implementation.

## Important APIs/data structures
`SelectRankConstructChecker` derives virtually from `BaseChecker`, accepts `SemanticsContext &` in its constructor, and exposes `void Leave(const parser::SelectRankConstruct &)`. It also declares `const SomeExpr *GetExprFromSelector(const parser::Selector &)`.

## Control flow
The header defines no runtime logic. The traversal framework calls `Leave` after the construct has been visited, allowing the implementation to inspect already-analyzed selector and case expressions.

## Dependencies
The header includes `flang/Parser/parse-tree.h` because it names `parser::SelectRankConstruct` and `parser::Selector` directly, and includes `flang/Semantics/semantics.h` for checker infrastructure and `SomeExpr`.

## Integration points
The checker interface integrates with Flang's semantic visitor set. The helper's return type ties the checker to expression-analysis annotations stored on parse nodes.

## Risks
The include guard name uses `CHECK_SELECT_STMT_H_`, which is broad and could be confused with other select-statement checkers if new headers are added. Any parser node refactoring must update both this declaration and the `.cpp` tuple accesses.

## Test/build signals
A successful semantics build validates the direct parse-tree dependency and visitor signature. Behavioral tests should exercise the `.cpp` rules through normal semantic analysis of `SELECT RANK` source programs.
