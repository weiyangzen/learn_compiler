# Research: sources/llvm-project/lldb/include/lldb/Utility/Baton.h

## Purpose

`Baton.h` declares a callback-baton ownership abstraction so callbacks can carry opaque data with well-defined cleanup behavior.

## Important APIs and Data Structures

- `Baton` is an abstract base with `data()` and `GetDescription()`.
- `UntypedBaton` wraps a raw `void *` and does not delete it.
- `TypedBaton<T>` owns a `std::unique_ptr<T>`, exposes typed access through `getItem()`, and returns the raw item from `data()`.

## Control Flow

Callback-owning code stores a `Baton` polymorphically. When the owner is destroyed, the baton destructor runs; typed batons release their owned object, while untyped batons leave cleanup to external code.

## Dependencies

The header depends on LLDB description-level enums, public types, LLVM raw streams, and `std::unique_ptr`.

## Integration Points

Any LLDB subsystem with C-style callbacks or listener/event callbacks can use batons to carry callback context while centralizing lifetime policy.

## Risks

`UntypedBaton` deliberately does not own its pointer, so misuse can leak or dangle. `TypedBaton::data()` erases type information, requiring callback code to cast correctly. Empty typed descriptions may limit diagnostics.

## Test/Build Signals

Signals include correct destructor cleanup for typed payloads, no accidental deletion for untyped payloads, and readable descriptions where subclasses override them.
