# Research: sources/gcc/libiberty/strerror.c

## Purpose
Extends plain libc errno support by building portable name and message lookup tables, plus reverse lookup helpers, for platforms whose native `strerror` or `sys_errlist` coverage is incomplete.

## Important APIs/Data Structures
Exported APIs include `errno_max`, `strerror` when the host lacks it, `strerrno`, and `strtoerrno`. Important internal structures are `struct error_info`, the static `error_table[]`, the lazily allocated `error_names` table, and optionally a synthesized `sys_errlist`/`sys_nerr` pair when the host does not provide one.

## Control Flow
`init_error_tables` first scans the compile-time `error_table` to determine the maximum errno value, then lazily allocates and populates the symbolic-name table and, if necessary, the message table. `errno_max` returns the useful maximum across both name and message tables. `strerror` validates the input range, falls back to `"Error <n>"` when an index is in range but unmapped, and may return `NULL` for entirely out-of-range values. `strerrno` mirrors that logic for symbolic names, and `strtoerrno` performs a linear scan over `error_names` to map a symbolic token back to an integer.

## Dependencies
Includes `config.h`, `ansidecl.h`, `libiberty.h`, `stdio.h`, `errno.h`, optional `stdlib.h`, and optional `string.h`. It also conditionally interposes on host `sys_errlist` declarations via preprocessor renaming to avoid type conflicts.

## Integration Points
This module is a shared utility layer for diagnostics, tests, and helpers such as `xstrerror.c`. It offers both human-readable messages and stable symbolic errno names, which is more useful for compiler diagnostics and portable tests than raw host `strerror` alone.

## Risks
Initialization failure due to low memory is tolerated silently, leaving later lookups to limp along with partial functionality. `strtoerrno` uses a linear scan, which is fine for tiny tables but intentionally not optimized. The tables depend on the compile-time set of `E*` macros, so coverage differs by host. Returned fallback strings live in static buffers and are overwritten by later calls.

## Test/Build Signals
The file contains a `#ifdef MAIN` dump program that prints all known mappings, which serves as a built-in manual verification mode. There is no dedicated testsuite file in the provided list.
