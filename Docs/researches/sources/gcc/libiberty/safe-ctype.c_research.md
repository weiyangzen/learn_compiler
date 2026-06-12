# Research: sources/gcc/libiberty/safe-ctype.c

## Purpose
This file provides the backing tables for libiberty's locale-independent character classification and case-mapping macros from `safe-ctype.h`. Its goal is to replace libc `ctype.h` behavior with deterministic ASCII semantics that are safe for all `signed char`, `unsigned char`, and `EOF` inputs.

## Important APIs and Data Structures
The important exported data objects are:
- `_sch_istable[256]`: bitmask classification table used by `ISALPHA`, `ISDIGIT`, `ISSPACE`, `ISIDNUM`, and related macros.
- `_sch_tolower[256]`: ASCII-only lowercase mapping table.
- `_sch_toupper[256]`: ASCII-only uppercase mapping table.

Internal macro layer:
- Short aliases such as `bl`, `cn`, `di`, `lo`, `pn`, `pr`, `sp`, `up`, and `xd` map to classification bit constants from `safe-ctype.h`.
- Composite mask macros such as `L`, `XL`, `U`, `XU`, `D`, `P`, `_`, `C`, `Z`, `M`, `V`, `T`, and `S` encode the table values for each byte.

## Control Flow
There is no runtime control flow beyond table lookup. The file is effectively static data initialization compiled differently depending on the host character set configuration.

Compile-time flow:
- Confirm `EOF == -1`.
- Select the `HOST_CHARSET_ASCII` table implementation.
- Reject unsupported host encodings with `#error` for EBCDIC or unknown charsets.

At runtime, callers never invoke functions from this file directly; they index the exported tables through `safe-ctype.h` macros.

## Dependencies
- Includes `ansidecl.h`, `safe-ctype.h`, and `<stdio.h>` for `EOF`.
- Relies on `HOST_CHARSET` configuration values supplied by the build.
- Depends on bit definitions declared in `safe-ctype.h`; this file is the data implementation for those macros.

## Integration Points
- Shared across parser/lexer-style code in libiberty and GCC that requires stable ASCII classification.
- The Rust demangler in this batch depends on these macros for safe parsing of mangled names.
- Because the macros ignore locale, this file is suitable for compiler front ends, preprocessors, and object-file readers where locale-sensitive classification would be a bug.

## Risks
- The implementation only supports ASCII hosts; EBCDIC explicitly fails the build.
- High-bit bytes are classified as zero in the ASCII table, which is correct for "C locale ASCII tools" but can surprise callers expecting UTF-8-aware classification.
- Because behavior is table-driven and not locale-aware, code that accidentally uses it for user-facing natural-language text would get intentionally restricted semantics.

## Test and Build Signals
- Strong compile-time signal: `#error "<safe-ctype.h> requires EOF == -1"` and charset `#error` branches prevent silent misbuilds.
- The code is data-only and deterministic, so validation pressure is mainly on macro consumers rather than on this file's runtime behavior.
- The extensive file comment documents the exact accepted character classes, which acts as an embedded spec for tests elsewhere.
