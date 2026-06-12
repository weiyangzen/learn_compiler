# Research: sources/llvm-project/flang/lib/Semantics/check-purity.h

## Purpose

This header declares `Fortran::semantics::PurityChecker`, a lightweight semantic visitor for selected purity checks in Flang. It exposes visitor hooks for executable constructs, subroutine/function subprograms, and main programs, and stores the minimal traversal state needed to determine whether the current node is inside a pure subprogram.

## Important APIs/Data Structures

- `PurityChecker` inherits virtually from `BaseChecker`, matching the semantic checker visitor framework.
- The constructor stores a `SemanticsContext&` for diagnostics.
- Public visitor hooks:
  - `Enter(const parser::ExecutableConstruct&)`
  - `Enter`/`Leave` for `parser::SubroutineSubprogram`
  - `Enter`/`Leave` for `parser::FunctionSubprogram`
  - `Enter`/`Leave` for `parser::MainProgram`
- Private helpers:
  - `InPureSubprogram() const`
  - `HasPurePrefix(const std::list<parser::PrefixSpec>&) const`
  - `Entered(parser::CharBlock, const std::list<parser::PrefixSpec>&)`
  - `Left()`
- Private state:
  - `context_` for diagnostic emission.
  - `depth_`, initialized to zero, representing current traversal nesting through main program/subprogram contexts.
  - `pureDepth_`, initialized to `-1`, representing the depth at which the active pure subprogram began.

## Control Flow

The header establishes the visitor contract. The implementation uses the subprogram `Enter` hooks to inspect prefix specs and update `depth_`/`pureDepth_`, uses corresponding `Leave` hooks to unwind that state, and uses executable-construct `Enter` to report image control statements when `InPureSubprogram()` is true. Main-program hooks also adjust `depth_`, making contained subprograms appear as internal subprograms for the implemented checks.

## Dependencies

The header includes `flang/Semantics/semantics.h` for `BaseChecker` and `SemanticsContext`, includes `<list>` for prefix lists, and forward declares parser node types to keep the header small. Full parse-tree definitions are only needed in the implementation.

## Integration Points

- The checker plugs into Flang semantic traversal through `BaseChecker` and parser-node-specific visitor overloads.
- It depends on parser prefix specs being available on function/subroutine statement nodes in the implementation.
- Diagnostics flow through the shared `SemanticsContext` owned by the semantic pass.

## Risks

- The depth counters are intentionally simple; adding more subprogram-like parser nodes or changing traversal ownership may require new visitor hooks.
- The header does not expose reset APIs, so instances are expected to be used for a single coherent traversal.
- Because only forward declarations are present for parser nodes, signature changes in parser types will appear as compile errors in implementation or call sites rather than in this header alone.

## Test/Build Signals

- Build signal: this header should compile anywhere `semantics.h` and parser forward declarations are sufficient; implementation builds validate full parser tuple access.
- Semantic test signal: tests should instantiate traversal paths that call every public hook, especially entering/leaving main programs and nested function/subroutine subprograms.
- Regression signal: a stale or missing hook would show up as purity diagnostics not firing for image control statements or internal subprogram purity inheritance cases.
