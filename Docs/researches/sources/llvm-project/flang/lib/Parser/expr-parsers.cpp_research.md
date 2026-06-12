# Research: sources/llvm-project/flang/lib/Parser/expr-parsers.cpp

## Purpose
This file implements per-type parsers for Fortran expressions and expression-adjacent constructs such as array constructors, structure constructors, assignment statements, pointer assignment, WHERE, and FORALL.

## Important APIs/data structures
- Literal and constructor parsers include `BOZLiteralConstant`, `ArrayConstructor`, `AcSpec`, `AcValue`, `AcImpliedDo`, and `ConditionalExpr`.
- Expression precedence is implemented through local parser structs: `MultOperand`, `AddOperand`, `Level2Expr`, `Level3Expr`, `Level4Expr`, `AndOperand`, `OrOperand`, `EquivOperand`, and `Level5Expr`.
- `Parser<Expr>::Parse` is specialized for the top-level expression parser.
- `DefinedOpName`, `SpecificationExpr`, `AssignmentStmt`, `PointerAssignmentStmt`, `WhereConstruct`, `WhereStmt`, `ForallConstruct`, and `ForallStmt` are defined here.

## Control flow
Primary expressions are parsed from literals, conditionals, parenthesized expressions, function references, designators, substring inquiries, structure constructors, array constructors, and extensions. Precedence levels then build the expression tree bottom-up. Exponentiation is right-recursive; multiplication, division, addition, subtraction, concatenation, logical AND/OR/EQV/NEQV, and defined binary operators are parsed iteratively for left associativity. Relational parsing allows at most one relation. WHERE and FORALL constructs parse a header statement, repeated body constructs, optional alternatives, and required end statements.

## Dependencies
- Uses `basic-parsers.h`, `misc-parsers.h`, `stmt-parser.h`, `token-parsers.h`, and `type-parser-implementation.h`.
- Uses expression aliases from `expr-parsers.h` and parse-tree nodes from `flang/Parser/parse-tree.h`.
- Depends on token parsers and character helpers for literals and punctuation.

## Integration points
- Supplies `expr`, `assignmentStmt`, `pointerAssignmentStmt`, `whereConstruct`, `whereStmt`, `forallConstruct`, and `forallStmt` used by executable and I/O parsers.
- Relies on `Fortran-parsers.cpp` for literal constants, type specs, names, designators, and structure constructors.
- Feature gates handle triplets in array constructors, signed mult operands, abbreviated logical operators, alternative not-equal spelling, XOR spelling, `%LOC`, and punctuation in defined operator names.

## Risks
- Alternative order in `primary` prevents ambiguous misparses; changing it can affect function/designator/constructor recognition.
- `ConditionalExprLookahead` exists to avoid exponential backtracking in nested parentheses; removing it risks performance regressions.
- Parse-time categories defer many distinctions to semantics, including pointer target kind, data/procedure references, and array/vector subscripts.
- Source ranges are extended manually across iterative operators; missing extension affects diagnostics and later tooling.

## Test/build signals
- Parser tests should cover operator precedence/associativity, defined operators, conditional expressions, array constructors, WHERE/FORALL constructs, and assignment ambiguity.
- Extension tests should verify feature-gated spellings and diagnostics.
- Performance tests around deeply nested parentheses and non-conditional expressions are useful because of the lookahead optimization.
