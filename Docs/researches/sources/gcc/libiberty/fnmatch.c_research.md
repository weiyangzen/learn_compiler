# Research: sources/gcc/libiberty/fnmatch.c

## Purpose
Provides a libc-compatible `fnmatch` fallback for wildcard filename matching.

## Important APIs/Data Structures
Exports `fnmatch(const char *pattern, const char *string, int flags)`. It operates directly on the input strings and flag bits such as `FNM_FILE_NAME`, `FNM_PERIOD`, `FNM_NOESCAPE`, `FNM_CASEFOLD`, and `FNM_LEADING_DIR`.

## Control Flow
The matcher scans the pattern left-to-right and dispatches on metacharacters `?`, `*`, `[`, and `\\`. `*` handling is recursive, character classes are parsed inline, and plain characters compare directly after optional case folding.

## Dependencies
Depends on `<fnmatch.h>`, `<errno.h>`, and `safe-ctype.h`. It also has glibc-related build elision so the file is skipped when the system implementation is preferred.

## Integration Points
Useful for shells, archive tools, and build tooling that need predictable wildcard semantics even on platforms lacking a suitable libc `fnmatch`.

## Risks
The recursive `*` path can be slow on adversarial patterns. Semantics are tightly coupled to GNU/POSIX flag behavior, so portability issues tend to show up as mismatches with the host libc or user expectations.

## Test/Build Signals
Build behavior depends on `_LIBC` and `__GNU_LIBRARY__` guards. Pattern-matching regressions require dedicated behavioral tests because compile success says little about semantic compatibility.
