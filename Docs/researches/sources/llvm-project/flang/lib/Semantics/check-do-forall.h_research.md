# Research: sources/llvm-project/flang/lib/Semantics/check-do-forall.h

## Purpose

`check-do-forall.h` declares `DoForallChecker`, the semantic checker for DO/FORALL constructs and related statement forms. It provides the callback surface used by parse-tree traversal to enforce loop, concurrent, FORALL, branch, and index-variable redefinition rules.

## Important APIs and Data Structures

- `ENUM_CLASS(StmtType, CYCLE, EXIT)` gives the implementation a compact enum for branch diagnostics.
- `DoForallChecker` derives virtually from `BaseChecker` and stores a `SemanticsContext &`.
- Public `Enter()`/`Leave()` overloads cover assignment, calls, I/O specs, `CycleStmt`, `ExitStmt`, `DoConstruct`, `ForallConstruct`, `ForallStmt`, `ForallAssignmentStmt`, expressions, implied-do nodes, and `StatVariable`.
- Private state includes `exprDepth_`, used to restrict expression actual-argument checks to top-level expressions, and `nestedWithinConcurrent_`, a list of active concurrent index-variable kinds.
- Private helper declarations include `SayBadLeave()`, `CheckDoConcurrentExit()`, `CheckForBadLeave()`, and `CheckNesting()`.

## Control Flow

The header itself does not implement behavior, but it defines the traversal hooks used by the implementation. Parser walking calls `Enter()` when it reaches loop or branch constructs and `Leave()` after completing statements and expressions. The implementation uses these hooks to activate/deactivate index variables, check headers and bodies, and detect illegal attempts to leave protected constructs.

## Dependencies

- Includes `flang/Common/idioms.h` for enum utilities.
- Includes `flang/Semantics/semantics.h` for `BaseChecker`, `SemanticsContext`, construct stack types, and index-variable kinds.
- Forward-declares parser node types to keep the header narrow and avoid including the full parse tree.

## Integration Points

- Instantiated by semantic pass orchestration that walks parser trees with checker objects.
- Coordinates with `SemanticsContext` for active index variables, diagnostics, construct stack, and expression lookup.
- Its overload list must match parser node types used by the traversal framework; missing callbacks mean associated semantic constraints are not enforced.

## Risks

- Adding a new implementation callback without declaring it here will keep traversal from invoking it.
- The checker assumes expression enter/leave nesting is balanced so `exprDepth_` returns to zero correctly.
- `nestedWithinConcurrent_` is manually maintained across enter/leave of DO CONCURRENT and FORALL constructs; callback imbalance can affect later diagnostics.
- Because parser nodes are forward-declared, signature drift in parser type names must be reflected here.

## Test/Build Signals

- Build signal: signature mismatches between this header and `check-do-forall.cpp` fail compilation.
- Traversal signal: semantic tests for every declared callback category help confirm the checker is registered and parse-tree walking reaches the intended overloads.
- State-balance signal: nested DO CONCURRENT/FORALL tests can expose `exprDepth_` or `nestedWithinConcurrent_` imbalance through missing or excessive diagnostics.
