# Research: sources/llvm-project/flang/lib/Semantics/check-arithmeticif.h

## Purpose
`check-arithmeticif.h` declares the semantic checker for arithmetic IF statements.

## Important APIs/data structures
The main class is `ArithmeticIfStmtChecker : public virtual BaseChecker`. It stores `SemanticsContext &context_`, is constructed from a `SemanticsContext &`, and declares `void Leave(const parser::ArithmeticIfStmt &)`.

## Control flow
The header has no implementation flow. The leave callback indicates validation is performed after the arithmetic IF parse subtree has been visited and expression information is available.

## Dependencies
It includes `flang/Semantics/semantics.h` and forward-declares `parser::ArithmeticIfStmt`.

## Integration points
The checker is registered with the semantics traversal to validate arithmetic IF expressions. It depends on expression resolution from earlier traversal phases and label validation from resolve-labels.

## Risks
Any new parser representation for arithmetic IF must update the callback signature. Since arithmetic IF is legacy/deleted in newer standards, feature gating likely occurs outside this checker and must remain coordinated.

## Test/build signals
Compilation catches callback signature mismatch. Behavioral coverage is provided by `check-arithmeticif.cpp` tests.
