# Research: sources/llvm-project/flang/lib/Semantics/check-directive-structure.h

## Purpose

`check-directive-structure.h` provides template infrastructure for semantic structure checks shared by directive languages such as OpenMP and OpenACC. It centralizes clause legality, clause grouping, required clause checks, begin/end matching, positive-parameter checks, and illegal branching out of directive regions.

## Important APIs and Data Structures

- `DirectiveClauses<C, ClauseEnumSize>` groups four clause sets for a directive: allowed, allowed once, mutually exclusive, and required-one-of.
- `NoBranchingEnforce<D>` is a parse-tree walker that detects invalid `RETURN`, `GOTO`, `EXIT`, and `CYCLE` control flow out of directive constructs.
- `DirectiveStructureChecker<D, C, PC, ClauseEnumSize>` is a template base class for directive-specific checkers. `D` is directive enum type, `C` is clause enum type, `PC` is parser clause node type.
- `DirectiveContext` holds the current directive source, directive enum, active clause source/node, allowed clause sets, clause multimap, ordered actual clauses, end-directive clauses, and current clause group.
- `ClauseMapTy` is a `std::multimap<C, const PC *>`, allowing repeated clauses to be recorded when repetition is legal or diagnostically useful.
- `LabelCollector` is a helper walker used before `NoBranchingEnforce` so OpenACC `GOTO` checks can distinguish jumps to labels inside a block from jumps outside it.

## Control Flow

Directive-specific subclasses push a `DirectiveContext` with `PushContext()` or `PushContextAndClauseSets()`, update directive and clause state while traversing parser nodes, then call protected helpers to enforce rules.

`CheckAllowed()` verifies whether a clause belongs to one of the current allowed sets. It reports disallowed clauses, duplicate allowed-once clauses, and mutually exclusive allowed-exclusive clauses. On success it records the clause in `clauseInfo`, `actualClauses`, and the current group.

`CheckRequireAtLeastOneOf()` emits either an error or portability warning if none of the required clauses appears. `CheckAtLeastOneClause()` enforces directives that require any clause. `CheckOnlyAllowedAfter()`, `CheckNotAllowedIfClause()`, `CheckAllowedOncePerGroup()`, and `CheckMutuallyExclusivePerGroup()` perform ordering and grouping restrictions.

`CheckNoBranching()` first collects labels from a parser block, then walks the block with `NoBranchingEnforce`. That walker tracks current statement source and nested `DoConstruct` count. It rejects `RETURN`, checks OpenACC compute-region `GOTO` targets, verifies named `EXIT`/`CYCLE` against the Fortran construct stack, and rejects unlabeled `EXIT`/`CYCLE` when no loop is nested inside the directive. OpenMP/OpenACC loop directives are exempted where an unlabeled `CYCLE` is allowed to target an enclosed loop.

Begin/end directive matching is handled by `CheckMatching()` and `SayNotMatching()`. Numeric clause operands are validated by `RequiresConstantPositiveParameter()`, `OptionalConstantPositiveParameter()`, and `RequiresPositiveParameter()`.

## Dependencies

- Uses `flang/Common/enum-set.h` for compact clause sets.
- Uses `flang/Semantics/semantics.h` and `tools.h` for `SemanticsContext`, `BaseChecker`, construct stack lookup, and node-name helpers.
- Uses parser node types through semantic headers and parse-tree walking conventions.
- Uses LLVM utilities: directive enum types from OpenMP/OpenACC namespaces, `llvm::iterator_range`, and `llvm::make_range`.
- Uses C++ containers: `std::vector`, `std::list`, `std::set`, `std::multimap`, and `std::unordered_map`.

## Integration Points

- Intended as a base for OpenMP, OpenACC, or other directive checkers that provide directive/clause enum names through `getDirectiveName()` and `getClauseName()`.
- Relies on parser tree walkers calling `Pre()` and `Post()` overloads consistently.
- Uses `SemanticsContext::Say()` and `Warn()` for diagnostics and attaches source notes to enclosing directive locations.
- Uses `context_.constructStack()` even though OpenMP/OpenACC constructs are not native Fortran constructs, so branch-out checks infer escapes by comparing named Fortran constructs.

## Risks

- The template is shared infrastructure; changes can affect multiple directive frontends.
- Branching checks rely on construct-stack interpretation and source identity of construct names, which can be fragile if parser/source ownership changes.
- Clause state is mutable and stack-based; forgetting to reset partial context or current groups can produce misleading duplicate or grouping diagnostics.
- `CheckAllowed()` records clauses only after passing legality checks; later checks must account for rejected clauses not appearing in `actualClauses`.
- The OpenMP/OpenACC special cases for unlabeled `CYCLE` are hard-coded directive enum lists and can fall behind new combined loop directives.
- `RequiresPositiveParameter()` only checks when `GetIntValue()` succeeds; nonconstant or unevaluated expressions may need validation elsewhere.

## Test/Build Signals

- Build signal: because this is a template header, errors surface in directive-specific instantiations rather than in a standalone object file.
- Directive tests should cover allowed/disallowed clauses, duplicate clauses, mutually exclusive clauses, clause grouping separated by a separator clause, required clause sets, begin/end mismatch diagnostics, and positive parameter validation.
- Branching tests should cover `RETURN`, named and unnamed `EXIT`/`CYCLE`, OpenACC compute-region `GOTO` to inside/outside labels, nested `DO` constructs, and OpenMP/OpenACC loop exceptions.
- Regression tests should verify diagnostics include both offending statement/clause source and enclosing directive attachment where applicable.
