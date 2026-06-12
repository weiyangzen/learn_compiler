# Research: sources/gcc/libgfortran/runtime/string.c

## Purpose
Collects shared Fortran/C string conversion utilities plus a small async-signal-safe integer-to-decimal formatter used elsewhere in the runtime.

## Important APIs/data structures
- Fortran string helpers: `fstrlen`, `fstrcpy`, `cf_strcpy`, `fc_strdup`, `fc_strdup_notrim`.
- Option parser helper: `find_option(st_parameter_common *cmp, const char *s1, gfc_charlen_type s1_len, const st_option *opts, const char *error_message)`.
- Integer formatting: `gfc_itoa(GFC_UINTEGER_LARGEST n, char *buffer, size_t len)`, plus local helpers `itoa64` and optional `itoa64_pad19`.
- Local portability fallbacks for `strnlen` and `strndup`.

## Control flow
- String copy functions either truncate or blank-pad to fixed Fortran destination lengths.
- Duplication helpers trim trailing blanks or preserve them depending on the API, then allocate C strings and abort on allocation failure.
- `find_option` trims trailing blanks, scans a `st_option` table case-insensitively, and calls `generate_error` on failure.
- `gfc_itoa` verifies buffer size, handles zero as a literal fast path, then formats from the end of a fixed buffer backward.
- On 128-bit integer targets it avoids slow full-width division by decomposing values into 64-bit chunks around `10^19`.

## Dependencies
- Includes `libgfortran.h`, `assert.h`, `string.h`, and `strings.h`.
- Depends on `os_error`, `generate_error`, and constants like `GFC_ITOA_BUF_SIZE`.

## Integration points
- Used widely by I/O, diagnostics, option parsing, and backtrace code paths.
- `gfc_itoa` is explicitly designed for async-signal-safe usage such as runtime backtracing.

## Risks
- The APIs mix Fortran fixed-length and C null-terminated conventions, so misuse can easily cause trimming or padding bugs.
- `find_option` turns lookup failure into runtime I/O error state, so consumers must expect side effects on `cmp`.
- The 128-bit fast-path math is correct only under the stated assumptions about maximum integer width and representable Fortran values.

## Test/build signals
- Coverage should include trimming, padding, truncation, empty strings, option matching, and large integer formatting including 128-bit edge cases where supported.
- Conditional fallbacks for `strnlen`, `strndup`, and `HAVE_GFC_INTEGER_16` make portability part of the test surface.
- The explicit async-signal-safety design of `gfc_itoa` argues for conservative changes.
