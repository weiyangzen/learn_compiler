# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llvm-prettyprinters/lldb/pointer-union.cpp

## Purpose

`pointer-union.cpp` is an LLDB formatter fixture for `llvm::PointerUnion`. It covers null variants, multiple pointer alternatives, derived-to-base assignment, virtual types, function-local types, nesting in `PointerIntPair`, and escape-coded variable-width tags.

## Important APIs/Data Structures

- `llvm::PointerUnion<Z *, float *>`, `PointerUnion<long long *, int *, float *>`, and `PointerUnion<Z *>` cover common arities.
- `llvm::PointerIntPair<llvm::PointerUnion<Z *, float *>, 1>` tests a union nested inside a low-bit pair.
- `HasVirtual` and `DerivedWithVirtual` stress formatting of polymorphic pointer alternatives.
- `Align4<I>` and `Align8<I>` force variable-width tag encoding when five alternatives exceed available low bits.

## Control Flow

`main()` builds initial unions and stops once. It assigns `z_float = &derived` and stops again, creates a virtual-base union and stops, creates a function-local-type union and stops, then creates variable-width tag unions and stops a final time.

## Dependencies

The fixture depends on `llvm/ADT/PointerUnion.h`, C `puts`, C++ alignment attributes, and debug information rich enough for LLDB to resolve template arguments and local types.

## Integration Points

LLDB pretty-printer tests use the named locals and breakpoints to verify type selection and pointer rendering. The variable-width case intentionally documents fallback behavior to `void *` when tag decoding is not formatter-friendly.

## Risks

Formatter expectations are tightly coupled to `PointerUnion` storage encoding and template metadata quality. Function-local and polymorphic types are especially sensitive to debugger type lookup regressions.

## Test/Build Signals

The meaningful signal is a lit-driven LLDB session that reaches all five markers and prints the expected active alternative or documented fallback. Compilation without enough debug info will make the fixture ineffective.
