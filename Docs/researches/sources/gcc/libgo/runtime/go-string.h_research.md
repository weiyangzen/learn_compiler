# Research: sources/gcc/libgo/runtime/go-string.h

## Purpose
This header defines lightweight C helpers for working with libgo’s `String` representation. It gives runtime C code fast inline equality checks and declares the rune-decoding helper shared with Go string processing.

## Important APIs/data structures
- `struct String`: not defined here, but assumed from `runtime.h` as `{ const byte *str; intgo len; }`.
- `__go_strings_equal(String s1, String s2)`: length check plus byte compare.
- `__go_ptr_strings_equal(const String *ps1, const String *ps2)`: null-safe pointer wrapper.
- `__go_get_rune(const unsigned char *, size_t, int32 *)`: external rune decoder declaration.

## Control flow
`__go_strings_equal` first compares lengths, then uses `__builtin_memcmp` over `s1.len` bytes. `__go_ptr_strings_equal` handles pointer nullability explicitly and delegates to the value comparator only when both pointers are non-null.

## Dependencies
- `<stddef.h>` for `NULL`/`size_t`.
- `String` and `int32` definitions from includers such as `runtime.h`.
- Compiler builtins for `memcmp`.

## Integration points
- Included by C runtime code that needs Go-string comparisons without calling back into Go.
- The declared `__go_get_rune` bridges string iteration and UTF-8 decoding logic implemented elsewhere.

## Risks
- The header assumes `String.str` points to at least `len` bytes; malformed strings would make `memcmp` unsafe.
- Since `String` is only forward-assumed here, includer order matters.

## Test/build signals
- Header-only logic means no direct object file or dedicated tests.
- Inlining and builtin use indicate performance-sensitive use inside runtime paths such as comparisons or map/type support.
