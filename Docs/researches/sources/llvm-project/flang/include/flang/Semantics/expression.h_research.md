# Research: sources/llvm-project/flang/include/flang/Semantics/expression.h

## Purpose
Declares the semantic expression analysis API. It converts parser nodes into typed `evaluate::Expr` objects, performs expression constraints, resolves calls/operators, folds constants, annotates parse tree nodes with typed expressions, and records symbol uses.

## Important APIs/Data Structures
- Parser utility `SourceLocationFindingVisitor` and `FindSourceLocation`.
- `SetExprHelper`, `SetExpr`, and `ResetExpr` attach typed expression wrappers to parse-tree nodes.
- `evaluate::ExpressionAnalyzer` wraps `SemanticsContext` and `FoldingContext`.
- `ExpressionAnalyzer::MaybeExpr` is `std::optional<Expr<SomeType>>`.
- Public analysis APIs cover expressions, variables, selectors, designators, data statement values, allocate/pointer objects, calls, assignments, pointer assignments, names, constructors, literals, and kind selectors.
- Constraint wrapper templates analyze scalar, constant, integer, logical, and default-character parser wrappers.
- Helper state tracks implied DO loops, WHERE/data-statement context, null pointer allowance, whole assumed-size allowance, saved typed-expression reuse, and iterative subexpression analysis.
- `ExprChecker` is a parse-tree walker that analyzes expressions and notes symbol uses.

## Control Flow
Semantic checking walks parse tree nodes, delegates expression-bearing nodes to `ExpressionAnalyzer`, folds constants when required, enforces rank/type constraints, resolves generics and procedure calls, builds designators and function references, and stores typed results back on parse nodes. `ExprChecker` controls traversal so analyzed nodes are not redundantly walked and updates context flags for WHERE bodies and data implied DOs.

## Dependencies
Includes semantic context, common indirection/restorer/visit helpers, evaluate characteristics/check/fold/tools/type headers, parser char-block/tree/visitor/tools headers, Fortran support, and standard containers/options/stacks/variants.

## Integration Points
This header is central to Flang semantic analysis. It connects parser trees, symbol tables, intrinsic procedure tables, generic resolution, folding, diagnostics, used-symbol tracking, assignment analysis, and later lowering via typed parse-tree annotations.

## Risks
Expression analysis is stateful and context-sensitive. Reusing saved typed expressions, allowing null pointers, allowing whole assumed-size arrays, and WHERE/data statement flags must be scoped carefully. Generic resolution and misparsed structure-constructor handling are complex and can affect diagnostics and overload choice. Constraint wrappers must reset invalid typed expressions to avoid stale data.

## Test/Build Signals
Tests should cover scalar/constant/type constraints, kind selectors, implied DO scoping, array and substring references, procedure/generic resolution, defined operators, assignments, pointer assignments, structure constructors, WHERE context, data statements, folding, diagnostics with source locations, and used-symbol collection. Build signals include successful compilation across parser/evaluate/semantics template boundaries.
