# Research: sources/llvm-project/flang/lib/Semantics/check-return.h

## Purpose
This header declares the semantic checker class responsible for `RETURN` statement validation. It exposes the visitor hook used by semantic traversal while keeping implementation details in the companion `.cpp` file.

## Important APIs/data structures
`ReturnStmtChecker` derives virtually from `BaseChecker`, stores a `SemanticsContext &`, and declares `void Leave(const parser::ReturnStmt &)`. The forward declaration of `parser::ReturnStmt` avoids pulling the full parse tree into the header.

## Control flow
The header itself has no runtime control flow. It defines the construction path that injects `SemanticsContext` and the visitor method that semantic traversal calls after a `ReturnStmt` subtree has been analyzed.

## Dependencies
The only direct include is `flang/Semantics/semantics.h`, which supplies `BaseChecker` and `SemanticsContext`. It also depends on the parser namespace for the forward-declared parse-tree node.

## Integration points
This class plugs into Flang's semantic pass infrastructure as one of the `BaseChecker` visitors. The `Leave` naming indicates it runs after expression analysis, matching the `.cpp` comment that scalar integer expression analysis is handled elsewhere.

## Risks
Because the header owns the checker interface, changes to the visitor signature must stay synchronized with parser node names and traversal registration. The context reference must outlive the checker instance.

## Test/build signals
Compilation of files including this header validates the forward declaration and base-class dependency. Behavioral tests belong to the `.cpp` implementation and should trigger diagnostics through the semantic traversal rather than invoking the class in isolation.
