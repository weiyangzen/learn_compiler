# Research: sources/llvm-project/flang/include/flang/Parser/parse-tree-visitor.h

## Purpose
Provides the generic `Walk()` traversal framework for Flang parse trees. Visitors can inspect const trees, while mutators can modify non-const trees, with `Pre()`/`Post()` hooks controlling traversal around each node.

## Important APIs/Data Structures
- Public `Walk(const A&, V&)` and `Walk(A&, M&)` forward to `detail::ParseTreeVisitorLookupScope`.
- `ParseTreeVisitorLookupScope` centralizes overloads so dependent calls can find the complete overload set.
- Overloads traverse primitives, strings, `CharBlock`, `std::list`, `Block`, `std::optional`, `std::tuple`, `std::variant`, `std::pair`, `common::Indirection`, `Statement`, and `UnlabeledStatement`.
- Trait-driven overloads handle parse-tree empty, tuple, union, wrapper, and constraint nodes using `EmptyTrait`, `TupleTrait`, `UnionTrait`, `WrapperTrait`, and `ConstraintTrait`.
- `WalkSource()` visits a node's `source` member when `HasSource<A>::value` is true.
- Specialized walkers cover `Name`, `Expr`, `ReadStmt`, `UseStmt`, `WriteStmt`, and format-specification structures.

## Control Flow
- For each node, traversal calls `visitor.Pre(x)` or `mutator.Pre(x)`; returning `false` skips children and normally suppresses `Post()` for that node.
- Containers and structural parse-tree nodes recursively walk their children in source/model order.
- `Block` is treated as a node with its own `Pre()`/`Post()` rather than only as a list of `ExecutionPartConstruct`.
- `Statement<T>` walks source and statement but deliberately does not visit the statement label.
- Expression traversal uses an explicit work stack in `IterativeWalk()` for intrinsic unary/binary expression trees to avoid C++ call-stack exhaustion on deeply nested expressions.

## Dependencies
- Depends on `parse-tree.h` for node definitions and parse-tree traits.
- Depends on `tools.h`, `flang/Common/enum-set.h`, and `flang/Common/visit.h`.
- Uses standard optional, tuple, variant, vector, pair, and type-trait facilities.
- Includes `format-specification.h` indirectly through parse-tree usage and has explicit walkers for format descriptor types.

## Integration Points
- Used by `dump-parse-tree.h`, semantic checks, parse-tree rewriting utilities, and any tooling that needs uniform traversal.
- New parse-tree node categories must either fit existing trait conventions or receive explicit `Walk()` overloads.
- Visitor objects must provide compatible `Pre()` and `Post()` overloads for all visited types or rely on generic templates.

## Risks
- Traversal semantics are part of many tools' implicit contract; changing child order or skipped fields can affect diagnostics, dumps, and transformations.
- The label omission in `Statement<T>` is intentional but can surprise visitors expecting every source component.
- Mutators can rewrite nodes during traversal, so they must preserve invariants expected by subsequent `Walk()` calls.
- Deep expression handling is iterative only for recognized intrinsic unary/binary shapes; other recursive structures can still depend on normal recursion.

## Test/Build Signals
- Build signals include successful template instantiation for representative const visitors and mutating visitors across the parse-tree type set.
- Tests should cover `Pre()` returning false, `Post()` order, optional/variant/tuple traversal, block traversal, source-member traversal, expression-depth robustness, and format-specification walking.
- Dumper output tests are useful indirect signals because `ParseTreeDumper` depends heavily on this traversal contract.
