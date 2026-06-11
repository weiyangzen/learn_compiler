# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCall.h

Source group: `group-004858-613fb4d125b0`
Grouped report: `Docs/researches/groups/group-004858-613fb4d125b0_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCall.h`
Purpose: declarations for CIR call abstraction types: callees, argument lists, and return slots.

Important symbols/configuration:
- `CIRGenCalleeInfo`: lightweight wrapper for a `FunctionProtoType` and/or `GlobalDecl`.
- `CIRGenCallee`: tagged union representing ordinary direct/indirect callees plus special cases:
  - builtin
  - pseudo-destructor
  - virtual call (stores `CallExpr`, method `GlobalDecl`, `this` address, and function type)
- `FunctionArgList`: vector of `VarDecl*` for formal parameters.
- `CallArg`: value-or-lvalue call argument wrapper with `getRValue`, `getKnownLValue`, `getKnownRValue`, `copyInto`, and single-use tracking via `isUsed`.
- `CallArgList`: vector wrapper with helpers `add`, `addUncopiedAggregate`, `addFrom`.
- `ReturnValueSlot`: wrapper around an optional destination `Address`.

Dependencies:
- `CIRGenValue.h`
- AST `GlobalDecl`
- MLIR operation pointers
- LLVM small vectors

Integration role:
- Provides the core data structures consumed by `CIRGenCall.cpp` and other emitters when building calls or signatures.
- Encodes delayed callee resolution for virtual dispatch and supports aggregate-by-lvalue argument passing without copying until needed.

Risks:
- `CIRGenCallee` uses a raw-pointer/tagged-union scheme with `uintptr_t` reinterpretation; correctness depends on strict invariants between `SpecialKind` tags and stored payloads.
- `CallArg` is intentionally single-use in some accessors; misuse can trip assertions or duplicate emission.
- `mlir::Operation *` is used instead of stronger typed handles for ordinary callees.

Study notes:
- This header is the vocabulary for the call-emission file.
- The most important design choice is that `CallArg` can carry either an `RValue` or an `LValue`, which delays copying aggregates until the emitter knows what form the call needs.
