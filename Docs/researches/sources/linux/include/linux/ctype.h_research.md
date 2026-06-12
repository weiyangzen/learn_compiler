# Research: sources/linux/include/linux/ctype.h

## Purpose
This header defines kernel character classification and ASCII case conversion helpers.

## Important APIs/data structures
It declares `_ctype[]` and bit masks for upper, lower, digit, control, punctuation, whitespace, hex digit, and hard-space classes. Macros/functions include `isalnum`, `isalpha`, `iscntrl`, `isgraph`, `islower`, `isprint`, `ispunct`, `isspace`, `isupper`, `isxdigit`, `isascii`, `toascii`, `isdigit`, `__tolower`, `__toupper`, `tolower`, `toupper`, `_tolower`, and `isodigit`.

## Control flow
Classification macros index `_ctype` using an unsigned-char cast, avoiding negative signed-char indexing. Case conversion adjusts ASCII alphabetic ranges only. `isdigit` may use the compiler builtin when available.

## Dependencies
It relies on the backing `_ctype` table being defined elsewhere and on compiler support for optional `__builtin_isdigit`.

## Integration points
This header is used broadly by parsers, sysfs/proc input handling, command-line parsing, string utilities, and drivers that need ASCII classification without libc.

## Risks
The helpers are ASCII-oriented, not locale-aware or Unicode-aware. Callers must not expect libc semantics beyond kernel-defined masks. Passing values outside byte range is normalized through unsigned-char casts for table lookups, but direct helpers like `_tolower` assume ASCII letters.

## Test/build signals
Unit-style table tests for all 256 byte values, ASCII case conversion tests, and parser tests using whitespace/digit/hex handling provide coverage.
