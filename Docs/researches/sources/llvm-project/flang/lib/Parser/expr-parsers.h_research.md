# Research: sources/llvm-project/flang/lib/Parser/expr-parsers.h

## Purpose
This header provides expression-category wrapper helpers and shared expression parser aliases used by declaration, executable, I/O, and OpenACC grammar files.

## Important APIs/data structures
- Template helpers `scalar`, `constant`, `integer`, `logical`, and `defaultChar` wrap parser results in parse-tree category types.
- `charLiteralConstantWithoutKind` parses raw single- or double-quoted character literals without skipping leading space.
- Shared category parsers include `scalarLogicalVariable`, `scalarDefaultCharVariable`, `scalarIntVariable`, `msgVariable`, `logicalExpr`, `scalarLogicalExpr`, `defaultCharExpr`, `scalarDefaultCharExpr`, `intExpr`, `scalarIntExpr`, `constantExpr`, `scalarExpr`, and constant variants.
- `boundExpr`, `teamValue`, and `doVariable` specialize common expression roles.
- `loopBounds()` overloads parse DO-loop bounds for scalar expressions or explicitly typed parser arguments.

## Control flow
The header is almost entirely constexpr parser composition. Wrapper helpers construct parse-tree category nodes around another parser. `loopBounds()` parses the loop variable, equals sign, lower/upper bounds, and optional step into the appropriate `LoopBounds` specialization.

## Dependencies
- Includes `basic-parsers.h`, `token-parsers.h`, `type-parsers.h`, and `flang/Parser/parse-tree.h`.
- Depends on externally defined parsers such as `expr`, `variable`, `name`, and token literal parsers.

## Integration points
- `Fortran-parsers.cpp` uses these aliases for kind selectors, type parameters, declarations, and allocation syntax.
- `executable-parsers.cpp` uses `loopBounds`, `scalarLogicalExpr`, and `scalarIntExpr` for DO, IF, SELECT, and coarray statements.
- `io-parsers.cpp` uses scalar character/integer/logical categories for I/O specifiers.
- `openacc-parsers.cpp` uses scalar expressions in clause argument parsing.

## Risks
- These wrappers express syntactic categories, not semantic type checks; callers must not assume parsing proves type correctness.
- `charLiteralConstantWithoutKind` intentionally does not skip space, so moving it into contexts that expect normal token spacing can change behavior.
- `loopBounds(scalarExpr)` permits non-integer loop bounds intentionally for later semantic checking.

## Test/build signals
- Expression and statement parser tests should cover scalar/category wrappers in I/O, allocation, DO loops, and OpenACC clauses.
- Semantic tests are needed to verify later phases reject category/type mismatches that parsing accepts.
- Header changes can produce broad compile failures because it is included by most grammar partitions.
