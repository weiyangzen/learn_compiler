# Research: sources/llvm-project/flang/lib/Semantics/check-declarations.h

## Purpose

`check-declarations.h` is the public header for Flang's static declaration checks. It exposes a single semantic pass entry point, `CheckDeclarations(SemanticsContext &)`, to run declaration validation after semantic data structures have been built.

## Important APIs and Data Structures

- `Fortran::semantics::SemanticsContext` is forward-declared and passed by mutable reference.
- `CheckDeclarations(SemanticsContext &)` is the only declared function. Its implementation lives in `check-declarations.cpp`.
- The include guard is `FORTRAN_SEMANTICS_CHECK_DECLARATIONS_H_`.

## Control Flow

The header has no executable control flow. It establishes the namespace and signature used by the semantic pipeline. Callers include this header, then invoke `CheckDeclarations(context)` to trigger the recursive declaration-checking pass implemented in the `.cpp`.

## Dependencies

The header intentionally avoids including heavyweight semantic headers. It only forward-declares `SemanticsContext`, which keeps compile dependencies small for users of this pass entry point.

## Integration Points

- Included by semantic orchestration code that needs to run declaration validation.
- Included by `check-declarations.cpp`, which provides the definition.
- The pass integrates with all later consumers through diagnostics and error flags stored in `SemanticsContext`.

## Risks

- The minimal API means any signature change would affect all pass drivers and implementation includes.
- Because only a forward declaration is present, this header cannot be used by callers that need `SemanticsContext` members without including additional semantics headers.
- It provides no configuration knobs; behavior is controlled through `SemanticsContext` language features and state.

## Test/Build Signals

- Build signal: include failures would indicate namespace, guard, or entry-point signature drift.
- Semantic test signal comes from tests of `check-declarations.cpp`, not from this header directly.
- API stability signal: downstream semantic pass wiring should continue to compile with only this declaration.
