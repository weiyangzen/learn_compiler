# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/FunctionSizeCheck.cpp

## Purpose
Implements `readability-function-size`, which reports functions exceeding configured thresholds for lines, statements, branches, parameters, nesting, or local variables.

## Important APIs/Data Structures
`FunctionASTVisitor` is a `RecursiveASTVisitor` that fills `FunctionInfo`: line count, statement count, branch count, variable count, nesting threshold, and source locations where nesting crosses the threshold. `TrackedParent` is an `llvm::BitVector` stack used to decide when non-compound statements should count. `StructNesting` suppresses variable counting inside lambdas, records, and statement expressions nested in the function.

## Control Flow
The constructor loads threshold options. `registerMatchers` binds non-instantiated functions and excludes lambda class methods. `check` traverses the function, counts metrics, computes body line span when begin/end are in the same file, compares every metric against its optional threshold, emits a primary diagnostic if any threshold is exceeded, and emits note diagnostics for each exceeded metric or nesting location.

## Dependencies
Uses Clang recursive AST visitors, AST matchers, source managers, diagnostics, and LLVM `BitVector`.

## Integration Points
Backs `FunctionSizeCheck.h` and uses clang-tidy configuration values such as `StatementThreshold` and `CountMemberInitAsStmt`. It operates on `FunctionDecl` nodes provided by clang-tidy matchers.

## Risks
Statement counting is AST-shape dependent and may diverge from user expectations, especially in macro-heavy code. Line counting is simple spelling-line subtraction and includes whitespace/comments but only when body endpoints are in one file. Lambdas are historically counted as part of enclosing functions rather than separately.

## Test/Build Signals
Tests should cover every threshold option, constructor initializer counting, structured bindings, nested records/lambdas, macro-heavy bodies, and note diagnostics for nesting threshold crossings.
