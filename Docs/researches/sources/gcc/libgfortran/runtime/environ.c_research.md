# Research: sources/gcc/libgfortran/runtime/environ.c

## Purpose
Initializes libgfortran runtime behavior from environment variables, including unit-number defaults, buffering behavior, locus printing, separators, and per-unit unformatted data-conversion rules.

## Important APIs/data structures
- Global `options_t options` stores runtime environment-derived settings.
- `secure_getenv(const char *name)` is provided as a fallback on targets lacking a secure libc implementation.
- The `variable` table drives generic initialization through `init_integer`, `init_boolean`, `init_sep`, and `init_unformatted`.
- `init_variables(void)` iterates the table and applies defaults plus parsing hooks.
- Unformatted conversion parsing uses `exception_t { int unit; unit_convert conv; }`, global parser state (`p`, `lastpos`, `unit_num`, `unit_count`, `do_count`, `elist`, `n_elist`, `endian`, `def`), and helpers `search_unit`, `next_token`, `push_token`, `mark_single`, `mark_range`, `do_parse`.
- `get_unformatted_convert(int unit)` is the query entry point for callers opening or operating on units.

## Control flow
- Startup initialization walks `variable_table`, seeds defaults, and optionally overwrites them from environment variables if syntactically valid.
- `init_sep` accepts only spaces plus at most one comma; invalid separators fall back to a single space instead of failing.
- `init_unformatted` parses `GFORTRAN_CONVERT_UNIT` in two passes: one counts referenced units for allocation sizing, the second fills a sorted exception table.
- `do_parse` first looks for a default conversion mode, then parses semicolon-separated exception clauses with optional ranges like `10-20`.
- Lookup is a binary search over the sorted exception list, returning either a unit override or the default conversion mode.

## Dependencies
- Includes `libgfortran.h`, string helpers, and optional `<unistd.h>`.
- Depends on libc environment APIs, user/group identity checks for fallback `secure_getenv`, and allocation helpers such as `xmallocarray`.
- Uses descriptor-independent runtime types like `unit_convert` and constants such as `GFC_CONVERT_*`.

## Integration points
- `main.c` calls `init_variables()` first in the runtime constructor.
- I/O/opening logic consumes `options` fields and `get_unformatted_convert` to choose buffering, unit mappings, and byte-order conversion defaults.
- Error and diagnostic code read `options.locus` and `options.backtrace`.

## Risks
- The parser intentionally ignores invalid environment input by resetting to defaults, which is robust but can hide misconfiguration.
- The parse state is file-global and not thread-safe during initialization or reparsing; this is acceptable only if configuration happens at startup.
- Duplicate unit specifications merge conversion bits on some targets (`HAVE_GFC_REAL_17`) and overwrite on others, which is subtle platform-specific behavior.

## Test/build signals
- The large amount of portability logic and grammar parsing implies strong need for runtime tests around `GFORTRAN_*` environment variables.
- Good cases include secure environment access, separator validation, explicit unit ranges, duplicate units, malformed tokens, and fallback defaults.
- Conditional compilation around `FALLBACK_SECURE_GETENV`, weak references, and `HAVE_GFC_REAL_17` signals target-dependent behavior that should be exercised in matrix builds.
