# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/string_utils.cpp

## Purpose
`string_utils.cpp` implements Scudo's small, allocator-friendly string formatting utility and `Printf` wrapper. It avoids relying on full libc formatting behavior inside allocator error and stats paths.

## Important APIs and Data Structures
The main implementation target is `ScopedString`, backed by `Vector<char, 256>`. Helpers format unsigned and signed integers, strings, and pointers. `vappend` implements a restricted printf parser supporting integer widths, `z` and `ll` lengths, hexadecimal, pointers, `%s` with limited precision and left justification, `%c`, `%%`, and selected `PRId64`/`PRIu64`-style `l` forms.

## Control Flow
`append` methods temporarily remove the null terminator, append formatted content, and restore termination through `ensureNullTerminated`. Numeric formatting builds digits in reverse into a fixed local buffer, pads when requested, then appends. `vappend` scans the format string, parses flags and length modifiers, dispatches by conversion, and uses raw checks for unsupported formats. `Printf` builds a `ScopedString` and sends it to `outputRaw`.

## Dependencies
The file depends on `string_utils.h`, common raw checks/output helpers, `<stdarg.h>`, and `<string.h>`.

## Integration Points
Fatal reports, allocator stats, quarantine stats, size-class map printing, and platform diagnostics use `ScopedString`. The `FORMAT` attributes in the header provide compile-time checking for public append and print calls even though runtime parsing is custom.

## Risks
The supported format language is intentionally narrow; unsupported format strings abort through raw checks. Width is stored in `u8`, so very large widths are not intended. Formatting code runs in sensitive allocator paths and must avoid unbounded allocation or libc dependencies beyond simple operations.

## Test and Build Signals
String unit tests cover formatting behavior. Many other tests indirectly cover it through stats and report output. Compile flags include format checking through the declarations.
