# Research: sources/gcc/libgo/runtime/go-setenv.c

## Purpose
This file implements the C-side environment update helper used by Go’s `syscall.Setenv` path.

## Important APIs/Data Structures
The only exported API is `setenv_c(String k, String v)`, aliased to `syscall.setenv__c`. It converts libgo `String` values into NUL-terminated C strings and then calls either `setenv` or `putenv` depending on platform support.

## Control Flow
The function normalizes nil strings to empty strings, conditionally allocates copied key/value buffers when the incoming Go string is not already NUL terminated, and then either calls `setenv` with overwrite enabled or constructs a single `key=value` buffer for `putenv`, which takes ownership. Temporary buffers are freed on the `setenv` path and retained on the `putenv` path as required.

## Dependencies
It depends on `config.h` feature macros, libc environment APIs, malloc/free, and libgo’s `String` representation from `runtime.h`.

## Integration Points
This is part of the syscall/environment bridge where Go code needs to mutate the process environment visible to C and child-process setup code.

## Risks
The code sits on tricky ownership boundaries: `putenv` takes ownership of the provided buffer, while `setenv` copies. This file also contains an obvious maintenance hazard in the `putenv` branch, where `len` is used without a local declaration in the file, so successful compilation depends on surrounding declarations or conditional paths staying aligned.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
