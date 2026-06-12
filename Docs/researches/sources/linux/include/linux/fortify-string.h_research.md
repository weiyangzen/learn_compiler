# Research: sources/linux/include/linux/fortify-string.h

## Purpose
This header implements Linux FORTIFY string and memory wrappers. It redirects common libc-like routines through inline checks that use compiler object-size knowledge to catch compile-time and runtime overflows while still falling back to underlying builtins or sanitizer intrinsics.

## Important APIs/Data Structures
- `__FORTIFY_INLINE`, `POS`, and `POS0` annotate overloaded inline wrappers with object-size metadata.
- `enum fortify_func`, `FORTIFY_REASON_*`, `fortify_panic`, and `fortify_warn_once` identify checked functions and report failures.
- Compile-time diagnostics include `__read_overflow*()` and `__write_overflow*()`.
- Fortified string APIs include `strncpy`, `strnlen`, `strlen`, `sized_strscpy`, `strlcat`, `strcat`, `strncat`, and `strcpy`.
- Fortified memory APIs include `memset`, `memcpy`, `memmove`, `memscan`, `memcmp`, `memchr`, `memchr_inv`, and `kmemdup`.
- `unsafe_memcpy()` provides an explicitly justified escape hatch with no FORTIFY bounds checks.

## Control Flow
Each wrapper captures destination/source object sizes, performs deterministic compile-time checks for constant lengths where possible, performs runtime checks where sizes are known, emits field-spanning warnings for suspicious member writes, and finally calls the selected underlying builtin, sanitizer entry point, or real symbol.

## Dependencies
The header depends on bug/reporting infrastructure, constants, limits, compiler object-size builtins, KASAN/KMSAN configuration, allocation hooks, and normal string/memory symbols.

## Integration Points
It is included by the kernel string API path and affects almost every subsystem that uses common copy, set, compare, or string helpers under FORTIFY builds.

## Risks
False positives can occur around flexible arrays, trailing arrays, or intentional multi-member copies; the comments direct such cases toward `struct_group()` or rare `unsafe_memcpy()` use. Runtime panics are deliberate security stops. Sanitizer builds use special underlying symbols and must avoid recursion.

## Test/Build Signals
Primary signals are compile-time overflow errors/warnings, KUnit overrides of `fortify_panic`, W=1 field over-read warnings, and successful builds under KASAN/KMSAN/non-sanitized configurations. Runtime tests should trigger known safe copies, warned field-spanning copies, and panic paths.
