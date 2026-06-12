# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_list.h

## Purpose
This header implements a small intrusive singly linked list template intended for sanitizer runtimes, especially components like ThreadSanitizer that need POD-friendly containers suitable for TLS and low-level runtime use.

## Important APIs/data structures
- `template <class Item> struct IntrusiveList`: stores `size_`, `first_`, and `last_` without constructors.
- Mutating operations: `clear`, `push_back`, `push_front`, `pop_front`, `extract`, `append_front`, `append_back`.
- Accessors: `empty`, `size`, `front`, `back`.
- Validation helper: `CheckConsistency`.
- Iteration support: nested `IteratorBase`, plus `Iterator` and `ConstIterator`.

## Control flow
- Empty-list state is represented entirely by zero fields; callers must call `clear()` before using non-zero-initialized storage.
- Push operations update `next` pointers on the embedded `Item` nodes and maintain `first_`, `last_`, and `size_`.
- `extract` requires both the previous node and the target node, reflecting the singly linked structure.
- `append_front` and `append_back` splice another intrusive list into this list and then clear the donor list.
- `CheckConsistency` walks from `first_` to `last_` and validates count and trailing null.

## Dependencies
- `sanitizer_internal_defs.h` for `uptr` and `CHECK` macros.
- `Item` must expose a writable `next` field compatible with the template logic.

## Integration points
- Designed for runtime subsystems that cannot use heavier STL containers during early init, signal handling, or TLS storage.
- Iterator support allows sanitizer code to use range-based loops without copying nodes.

## Risks
- There is no ownership management; lifetime is entirely external.
- The API assumes the embedded `next` pointer is valid and under exclusive control of the list.
- Because the type is intentionally POD-like, forgetting `clear()` on reused storage can create silent corruption until a `CHECK` fires.

## Test/build signals
- The file is header-only and simple enough that compilation into multiple sanitizer components is the main build signal.
- `CHECK` assertions in mutation and consistency paths act as the runtime verification layer.
- Lack of constructors and the POD requirement are explicit design constraints that downstream code must respect.
