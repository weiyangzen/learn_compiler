# Research: sources/linux/scripts/kconfig/util.c

## Purpose
`util.c` provides shared utility support for Kconfig: include-file tracking and growable string construction.

## Important APIs/Data Structures
`struct file` stores an included filename plus the parent include location. `file_hashtable` tracks already parsed files. Public APIs include `file_lookup()`, `str_new()`, `str_free()`, `str_append()`, `str_printf()`, and `str_get()`.

## Control Flow
`file_lookup()` recursively interns parent filenames, checks whether the requested file was already included, errors on repeated inclusion when a parent location is supplied, records new files, and appends the file to `autoconf_cmd` dependencies. Growable string helpers allocate an initial buffer, extend it as needed, append formatted text, and expose the backing string.

## Dependencies
It depends on hash/hashtable helpers, allocation helpers, `lkc.h`, and the global `autoconf_cmd` string used during parser setup.

## Integration Points
Lexer/source handling uses `file_lookup()` to canonicalize include paths and detect repeated includes. Parser and help/search formatting code use `struct gstr` helpers for generated text.

## Risks
Repeated include detection is strict and exits immediately, so include graph behavior depends on correct parent location propagation. `str_printf()` uses a fixed 10000-byte temporary buffer before appending, so single formatted messages larger than that are truncated.

## Test/Build Signals
`err_repeated_inc` and recursive include tests validate include diagnostics. General parser and frontend builds validate `gstr` use.
