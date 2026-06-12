# Research: sources/libtool/libltdl/lt__argz.c

## Purpose
This file provides a fallback implementation of GNU `argz` utilities for systems without a suitable libc implementation. Libltdl uses these helpers to manipulate path lists and unique filename collections in a compact NUL-separated format.

## Important APIs/Data Structures
- `argz_append(char **pargz, size_t *pargz_len, const char *buf, size_t buf_len)`.
- `argz_create_sep(const char *str, int delim, char **pargz, size_t *pargz_len)`.
- `argz_insert(char **pargz, size_t *pargz_len, char *before, const char *entry)`.
- `argz_next(char *argz, size_t argz_len, const char *entry)`.
- `argz_stringify(char *argz, size_t argz_len, int sep)`.
- Representation: one heap buffer holding concatenated strings separated by `'\0'`; length is tracked explicitly by `argz_len`.

## Control Flow
- `argz_append` grows the buffer with `realloc`, copies new bytes to the end, and updates the pointer/length pair.
- `argz_create_sep` copies an input string while converting delimiters to NUL separators, collapsing repeated delimiters and dropping leading delimiters.
- `argz_insert` normalizes an interior `before` pointer back to the start of an entry, reallocates the buffer, shifts tail data with `memmove`, and copies the new entry into the gap. If `before` is null, it falls back to append semantics.
- `argz_next` either starts iteration at the first entry or advances from the current entry to the next NUL-delimited segment, returning `NULL` at exhaustion.
- `argz_stringify` walks the buffer and replaces internal NUL separators with a caller-chosen character, leaving the final terminator intact.
- Errors are returned as `error_t` values, mainly `ENOMEM`; libltdl callers wrap these and translate them into `lt_dlerror` codes.

## Dependencies
- Configuration headers via `config.h` or `LT_CONFIG_H`.
- Public fallback header `<lt__argz.h>`.
- Standard C/POSIX headers: `assert.h`, `stdlib.h`, `sys/types.h`, `errno.h`, `string.h`.

## Integration Points
- `ltdl.c` uses these functions in path canonicalization and search-path walking:
  - `argz_create_sep` in `argzize_path`.
  - `argz_next` in `foreach_dirinpath`, `foreachfile_callback`, and ordered file-list construction.
  - `argz_append`/`argz_insert` indirectly through `lt_argz_insert`.
  - `argz_stringify` when rebuilding canonical search-path strings.
- `ltdl.mk` conditionally generates `libltdl/libltdl/lt__argz.h` from `lt__argz_.h`, making this file part of the portability layer.

## Risks
- These functions are assert-heavy and assume callers maintain consistent `(pointer, length)` invariants.
- `argz_insert` accepts interior pointers and silently normalizes them, which preserves compatibility but can mask caller mistakes.
- No duplicate suppression exists at this layer; ordering and uniqueness policies are left to higher-level wrappers such as `lt_argz_insertinorder`.

## Test/Build Signals
- `ltdl.mk` wires this file into `EXTRA_DIST` and conditionally arranges a generated header via `LTARGZH_EXISTS` and `BUILT_SOURCES`.
- `ltdl.c` contains a compatibility comment referencing a historic newlib `argz_insert` bug, which is why it keeps a local wrapper around insertion behavior.
