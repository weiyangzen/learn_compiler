# Research: sources/llvm-project/libc/test/src/string/memchr_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/string/memchr_test.cpp` tests byte search over raw memory for LLVM libc's `memchr`.

## Important APIs/Data Structures
The important API is `LIBC_NAMESPACE::memchr(const void *, int, size_t)`. Tests use raw arrays, explicit sizes, signed-byte values, and optional null-pointer death tests when null checks are enabled.

## Control Flow
Control flow covers multi-iteration wide reads, finding bytes after embedded nulls, non-null-terminated data, first/middle/last/null bytes, absent bytes, size-limited misses, source immutability, duplicate selection of the first occurrence, empty input behavior, repeated characters, and signed char lookup.

## Dependencies
Dependencies are `src/string/memchr.h`, `<stddef.h>`, `hdr/signal_macros.h`, and `Test.h`. CMake links `libc.src.string.memchr`.

## Integration Points
It integrates raw-memory search coverage into `libc-string-tests`, distinct from null-terminated string search helpers.

## Risks
Risks include no protected-page boundary checks in this file and reliance on optional null-check builds for death behavior. Vectorized overread bugs may require separate access-bound tests.

## Test/Build Signals
Build signal: target compiles with signal macros. Test signal: returned pointers or null results match byte position and length constraints, including embedded nulls and high-bit bytes.
