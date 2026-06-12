# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/string_utils.h

## Purpose
`string_utils.h` declares Scudo's scoped string builder and raw `Printf` helper used by allocator diagnostics.

## Important APIs and Data Structures
`ScopedString` owns a `Vector<char, 256>` that is kept null-terminated. Public methods include construction, `length`, `data`, `clear`, `vappend`, formatted `append`, typed numeric/bool appends, `ensureNullTerminated`, `output`, `reserve`, and `capacity`. Private helpers format numbers, unsigned values, signed decimals, strings, and pointers. `Printf` is declared with a format attribute.

## Control Flow
The header only declares behavior. Implementations in `string_utils.cpp` preserve the invariant that `String` always contains a trailing null byte after public append operations.

## Dependencies
The header depends on internal definitions, Scudo's `Vector`, and `<stdarg.h>`.

## Integration Points
Any component that needs diagnostic text without using standard string allocation includes this header. Reports, stats, quarantine, size-class maps, and Linux report functions are direct users.

## Risks
Callers may assume full `printf` support, but only the subset implemented in `string_utils.cpp` is valid. The returned `data()` pointer is owned by the `ScopedString` object and is only stable while the object lives and is not mutated.

## Test and Build Signals
String tests validate the implementation. Format attributes provide compile-time checking for many call sites in supported compilers.
