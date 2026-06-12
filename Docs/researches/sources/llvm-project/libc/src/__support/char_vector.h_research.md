# Research: sources/llvm-project/libc/src/__support/char_vector.h

## Purpose
Defines `LIBC_NAMESPACE_DECL::CharVector`, a tiny string-like append buffer for libc internals that need a mutable character sequence without depending on the C++ standard library. It starts with a fixed local buffer and grows through libc's malloc interfaces.

## Important APIs/Data Structures
- `CharVector::append(char)` appends one byte, doubles capacity when needed, and reports allocation failure with `false`.
- `CharVector::c_str()` writes a null terminator at the current index and returns the active backing pointer.
- `CharVector::length()` reports appended character count; the destructor frees only heap-backed storage.

## Control Flow
- Construction uses `local_buffer[64]`; the first growth allocates with `malloc`, later growth uses `realloc`.
- Growth copies existing bytes manually when moving from the local buffer to heap storage.
- No method performs caller-facing bounds checks beyond the internal grow path.

## Dependencies
- Depends on libc wrappers for `malloc`, `realloc`, and `free` plus `common.h`/`config.h` for inline and namespace macros.
- Uses only `size_t` from `<stddef.h>` and does not depend on STL string/vector facilities.

## Integration Points
- Suitable for formatting/parsing helpers that need an owned C string in freestanding libc builds.
- Allocation failure is surfaced by return value, so callers must propagate or handle partial append state.

## Risks
- If `realloc` fails, the overwritten `cur_str` loses the old allocation pointer, leaking the previous heap buffer and leaving the object unusable.
- `c_str()` mutates the current buffer and assumes there is capacity for a terminator; direct users must not write past `length()`.
- The class is move/copy unsafe by default because compiler-generated copying would duplicate ownership of `cur_str`.

## Test/Build Signals
- Compile coverage should include first-growth and repeated-growth paths with allocation failure injection.
- Runtime tests should check null termination, local-buffer operation, heap-buffer operation, and destructor behavior under sanitizers.
