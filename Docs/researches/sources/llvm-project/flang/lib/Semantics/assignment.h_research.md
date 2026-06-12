# Research: sources/llvm-project/flang/lib/Semantics/assignment.h

## Purpose
`assignment.h` declares the semantic checker interface for assignment-related validation and exposes a helper for pure-procedure copyability checks.

## Important APIs/data structures
The key public class is `AssignmentChecker : public virtual BaseChecker`. It declares visitor callbacks for `OmpDeclareReductionDirective`, `AssignmentStmt`, `PointerAssignmentStmt`, `WhereStmt`, `WhereConstructStmt`, `MaskedElsewhereStmt`, and `EndWhereStmt`.

The header forward-declares parser statement types, `AssignmentContext`, `Scope`, and `Symbol`. It stores the implementation in `common::Indirection<AssignmentContext>` and declares `CheckCopyabilityInPureScope`.

## Control flow
The header itself has no implementation flow, but its callback set shows the semantic traversal contract: entering assignments and pointer assignments triggers checks, while entering/leaving WHERE-related nodes maintains WHERE shape context.

## Dependencies
It includes `flang/Common/indirection.h`, `flang/Evaluate/expression.h`, and `flang/Semantics/semantics.h`. The exported pure-scope helper uses `parser::ContextualMessages`, `evaluate::Expr<evaluate::SomeType>`, and `Scope`.

## Integration points
Semantics traversal code instantiates `AssignmentChecker` through the checker set. `check-allocate.cpp` includes this header to reuse `CheckCopyabilityInPureScope`. The `extern template` for `common::Indirection<AssignmentContext>` pairs with the explicit instantiation in `assignment.cpp`.

## Risks
The hidden implementation reduces header coupling but requires the explicit indirection instantiation to remain synchronized. Adding assignment-related parse nodes requires both a declaration here and an implementation in `assignment.cpp`.

## Test/build signals
Compilation catches visitor signature drift against parser node types. Behavioral signals are the assignment, pointer assignment, pure procedure, and WHERE tests described for `assignment.cpp`.
