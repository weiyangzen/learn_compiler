# Research: sources/linux/tools/lib/argv_split.c

## Purpose
This file provides helper functions to split a whitespace-delimited string into a NULL-terminated argv-style vector and to free that vector.

## Important APIs/Data Structures
- Public functions: `argv_split(const char *str, int *argcp)` and `argv_free(char **argv)`.
- Internal helpers: `skip_arg()` advances to whitespace; `count_argc()` counts tokens after `skip_spaces()`.
- Returned data is `char **` where each element is separately allocated with `strndup()` and the array is allocated with `calloc()`.

## Control Flow
1. Count arguments by skipping leading whitespace and then non-whitespace runs.
2. Allocate `argc + 1` pointers so the vector is NULL-terminated.
3. Iterate through tokens again, duplicate each token, and append it.
4. On allocation failure after partial construction, call `argv_free()` and return `NULL`.
5. `argv_free()` frees each string, clears its slot, then frees the vector.

## Dependencies
- Linux tools headers: `<linux/kernel.h>`, `<linux/ctype.h>`, and `<linux/string.h>` for `skip_spaces`, `isspace`, and string helpers.
- libc allocation APIs.

## Integration Points
- Shared utility for tools that need simple command-line-like tokenization without quote handling.
- The file belongs to `tools/lib`, not libapi, and is compiled wherever its build file includes it.

## Risks
- No quote or escape processing; strings like `"a b"` become two arguments with quotes retained.
- If initial `calloc()` fails, `argcp` is not set, which callers must tolerate.
- Passing `NULL` for `str` would dereference immediately.

## Test/Build Signals
- Unit tests should cover empty strings, all-whitespace strings, multiple spaces, tabs/newlines, allocation failure, and `argcp == NULL`.
- Build requires the Linux tools compatibility headers that provide kernel-style string helpers in userspace.
