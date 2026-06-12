# Research: sources/llvm-project/libc/src/stdio/fopencookie.cpp

## Purpose
This file implements GNU-style `fopencookie`, allowing callers to create a `FILE *` backed by user-provided read, write, seek, and close callbacks.

## Important APIs/Data Structures
- Defines an internal `CookieFile` subclass of `LIBC_NAMESPACE::File`.
- Stores the opaque `cookie` pointer and `cookie_io_functions_t` callback table.
- Provides static callback adapters `cookie_write`, `cookie_read`, `cookie_seek`, and `cookie_close` that match the internal `File` virtual callback shape.
- Allocates a default-size buffer and `CookieFile` with `AllocChecker` and placement `new`.

## Control Flow
`fopencookie` allocates a buffer, then allocates a `CookieFile` configured with mode flags parsed from the mode string. File operations later flow through the static adapter functions, which call the user callbacks when present or return neutral results/errors when absent. Close deletes the `CookieFile` after a successful user close.

## Dependencies
It depends on stdio macro/type headers, `cookie_io_functions_t`, `off_t`, C++ allocation helpers, `__support/File/file.h`, alloc checking, errno support, and libc configuration macros.

## Integration Points
The resulting object participates in the same `File` abstraction as regular `fopen` streams, so generic `fread`, `fwrite`, `fprintf`, and close paths can operate on it through the public `FILE *` cast.

## Risks
Callback return conventions must match glibc-compatible expectations; negative or partial callback results are converted through `FileIOResult` only lightly. Allocation failure currently returns null but does not set errno in this file. Ownership is split between the `File`-owned buffer and the cookie object, so close-path correctness is important.

## Test/Build Signals
Tests should cover read, write, seek, close, null callbacks, allocation failure, and mode parsing. Build success requires the internal `File` abstraction and cookie type headers to be available.
