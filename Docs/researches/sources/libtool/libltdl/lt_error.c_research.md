# Research: sources/libtool/libltdl/lt_error.c

## Purpose
This file implements libltdl's global error-string mechanism: a built-in static error table, a dynamic extension table for user-added diagnostics, and getters/setters for the current thread-agnostic "last error" pointer.

## Important APIs/Data Structures
- Static state:
  - `last_error`: current error string pointer.
  - `error_strings[LT_ERROR_MAX][LT_ERROR_LEN_MAX + 1]`: compiled-in diagnostics from `lt_dlerror_table`.
  - `user_error_strings`: dynamically grown array of caller-supplied diagnostics.
  - `errorcount`: total number of registered error codes.
- Public/internal functions:
  - `lt_dladderror(const char *diagnostic)`.
  - `lt_dlseterror(int errindex)`.
  - `lt__error_string(int errorcode)`.
  - `lt__get_last_error(void)`.
  - `lt__set_last_error(const char *errormsg)`.

## Control Flow
- At startup, built-in error strings are available and `last_error` is null.
- `lt_dladderror` appends a user-supplied diagnostic pointer to `user_error_strings`, returns the assigned code, and increments `errorcount`. If growth fails, it returns `-1`.
- `lt_dlseterror` validates the requested code:
  - invalid codes trigger `INVALID_ERRORCODE`;
  - built-in codes map into `error_strings`;
  - user codes map into `user_error_strings`.
  In successful cases it stores the chosen message through `LT__SETERRORSTR`.
- `lt__error_string` is a direct indexed accessor for built-in codes only.
- `lt__get_last_error` and `lt__set_last_error` expose the mutable `last_error` slot used by `lt_dlerror` and internal macros.

## Dependencies
- Internal headers: `lt__private.h`, `lt_error.h`.
- Macros from the private layer: `LT__SETERROR`, `LT__SETERRORSTR`, `REALLOC`.
- The built-in error table definition comes from the `lt_dlerror_table` macro expansion in the headers.

## Integration Points
- Nearly every file in this subset reports failures by invoking `LT__SETERROR(...)`, which is backed by this implementation.
- `ltdl.c`'s `lt_dlerror` reads `last_error` through `LT__GETERROR` and clears it after each fetch.
- `lt__alloc_die_callback` in `ltdl.c` depends on this file to publish `NO_MEMORY` after allocation failures.

## Risks
- Error state is one global pointer, so concurrent calls from multiple threads would race and overwrite each other.
- User-added error strings are stored by pointer, not copied; callers must ensure the diagnostic string remains valid.
- There is no API here to free or compact `user_error_strings`, so repeated dynamic registrations grow monotonically.

## Test/Build Signals
- `lt_error.c` is part of the core library sources in `ltdl.mk`.
- The separation between code registration and last-error state provides two obvious verification points: mapping accuracy and one-shot consumption through `lt_dlerror`.
