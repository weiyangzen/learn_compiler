# Research: sources/llvm-project/flang/lib/Semantics/check-do-forall.cpp

## Purpose

`check-do-forall.cpp` implements semantic checks for `DO`, `DO CONCURRENT`, `FORALL`, loop-control variables, `CYCLE`/`EXIT` nesting, and redefinition of active index variables. It also enforces many Fortran constraints on `DO CONCURRENT` bodies, locality specs, FORALL assignments, impure calls, image control statements, and finalization/deallocation hazards.

## Important APIs and Data Structures

- `DoForallChecker` is the exported checker class declared in the header. It receives parse-tree enter/leave callbacks.
- `DoContext` is an internal helper for a single DO or FORALL context. It activates/deactivates index variables and performs loop/header/body checks.
- `DoConcurrentBodyEnforce` is a parse-tree walker that enforces restrictions inside a `DO CONCURRENT` block and records labels for later branch checks.
- `DoConcurrentVariableEnforce` is a walker used for `DEFAULT(NONE)` locality: it diagnoses variables from enclosing scopes that are used without an explicit locality spec.
- `IndexVarKind` is `SemanticsContext::IndexVarKind` and distinguishes active `DO` and `FORALL` index variables.
- `StmtType` distinguishes `CYCLE` and `EXIT` in nesting diagnostics.
- `ActualArgumentSet` plus `CollectActualArgumentsHelper` collects evaluated actual arguments so argument intent can be checked for index-variable redefinition.

## Control Flow

On entering a `DoConstruct`, `DoForallChecker` builds a `DoContext`, pushes `DO` onto `nestedWithinConcurrent_` for `DO CONCURRENT`, activates loop index variables, and checks the construct. On leave, it deactivates the same variables and pops the nesting stack.

For normal DO loops, `DoContext::CheckDoNormal()` validates that the loop variable and lower/upper/step expressions are integer, with real DO controls reported as a portability warning through the language feature machinery. It also warns for a zero step expression.

For `DO CONCURRENT`, `CheckDoConcurrent()` walks the body with `DoConcurrentBodyEnforce`, then applies `LabelEnforce` using collected labels, validates concurrent loop controls, and validates locality specs. Body enforcement rejects impure calls, problematic assignment/deallocation/finalization, image control statements, `RETURN`, restricted IEEE procedures, and `ADVANCE` I/O specifiers.

Concurrent header checking validates pure mask expressions, gathers index names, rejects limit/step references to index variables, rejects zero step expressions, and checks impure calls in bounds/stride. Locality checking prevents control and mask expressions from referencing variables named in `LOCAL`, validates `REDUCE` variable types against the reduction operator, and invokes `DoConcurrentVariableEnforce` when `DEFAULT(NONE)` appears.

FORALL entry activates index variables from the concurrent header and checks the header. `Leave(ForallAssignmentStmt)` validates that every active FORALL index is used on the assignment left-hand side, checks impure calls in LHS/RHS and defined assignment, and checks finalization purity.

`CYCLE` and `EXIT` are handled by `CheckNesting()`, which scans `context_.constructStack()` outward. It reports attempts to leave `DO CONCURRENT`, `CRITICAL`, or `CHANGE TEAM`, checks that `EXIT` does not target a `DO CONCURRENT`, and emits "no matching construct" diagnostics when no target is found.

Index-variable redefinition checks run on assignments, calls with actual arguments whose dummy intent is `OUT` or `INOUT`, top-level expressions containing procedure references, `NEWUNIT=`, `INQUIRE` integer variables, I/O `SIZE=`, input/output implied-do indices, and `STAT=` variables.

## Dependencies

- Local semantic headers: `check-do-forall.h` and `definable.h`.
- Evaluate APIs: calls, expressions, traversal, symbol collection, assignment extraction, impure-call discovery, dynamic typing, and finalization checks.
- Parser APIs: parse tree nodes, visitors, source-location utilities, and message literals.
- Semantics APIs: attributes, scopes, symbols, type utilities, construct stack, `SemanticsContext` index-variable tracking, and `LabelEnforce`.
- Standard containers and function utilities through included headers and semantic transitive includes.

## Integration Points

- Invoked as a parse-tree checker via `Enter()` and `Leave()` callbacks declared in `check-do-forall.h`.
- Uses `SemanticsContext::ActivateIndexVar()`, `DeactivateIndexVar()`, `GetIndexVars()`, `CheckIndexVarRedefine()`, and `WarnIndexVarRedefine()` to coordinate active index variable lifetime with other semantic checks.
- Relies on expression analysis having populated `typedExpr`, `typedCall`, and evaluated `Assignment` objects before these checks run.
- Uses `context_.constructStack()` to reason about nesting and named construct targets.
- Emits diagnostics directly through `SemanticsContext`, often attaching the enclosing `DO CONCURRENT` source.

## Risks

- Active index variable lifetime is order-sensitive. Enter/leave ordering must remain aligned with parse-tree traversal or redefinition diagnostics will be wrong.
- Body checks depend on typed expressions and typed calls; if expression checking has not run or failed, some impure-call and intent checks are skipped.
- `DO CONCURRENT` legality spans multiple semantic domains: finalization, polymorphic deallocation, image control, IEEE procedures, locality, labels, and purity. Changes in helper APIs can change behavior here unexpectedly.
- `DEFAULT(NONE)` enforcement detects variables by scope containment and can be sensitive to construct association, host association, and symbol resolution changes.
- FORALL index-use warnings merge symbols from assignment LHS and bounds/remapping expressions; changes can affect false positives around complex designators.
- Nested concurrent contexts use a list of `IndexVarKind`; errors in stack maintenance can change whether impure calls are errors or warnings.

## Test/Build Signals

- Build signal: compile failures usually indicate drift in parser node layouts, `SemanticsContext` index-variable APIs, evaluate assignment/call APIs, or semantic helper names.
- Tests should cover normal DO integer/real/noninteger controls, zero steps, DO variable definability, and redefinition through assignment, calls, I/O specs, implied-do controls, and `STAT=`.
- `DO CONCURRENT` tests should cover impure calls, image control, `RETURN`, `ADVANCE=`, IEEE status/flag calls, polymorphic deallocation, impure finals, label branching, header references to index variables, zero stride, locality specs, `DEFAULT(NONE)`, and `REDUCE` type checks.
- FORALL tests should cover index activation/deactivation, pure header/body expressions, assignment LHS index-use warnings, defined assignment, finalization purity, and nesting with `CYCLE`/`EXIT`.
- Diagnostics should be checked for attached enclosing construct notes on `DO CONCURRENT` errors.
