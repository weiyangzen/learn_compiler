# Research: sources/llvm-project/libc/test/src/string/memrchr_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/string/memrchr_test.cpp` tests reverse byte search over explicit memory ranges for LLVM libc's `memrchr`.

## Important APIs/Data Structures
The key API is `LIBC_NAMESPACE::memrchr(const void *, int, size_t)`. Tests use raw buffers, explicit lengths, signed-byte inputs, and optional null-pointer death checks.

## Control Flow
Control flow covers finding bytes after embedded nulls, non-null-terminated collections, first/middle/last/null bytes, absent bytes, size-limited misses, duplicate selection of the last occurrence, empty input, signed character lookup, zero length returning null, and null-pointer death when enabled.

## Dependencies
Dependencies are `src/string/memrchr.h`, `<stddef.h>`, `signal_macros`, and `Test.h`. CMake links `libc.src.string.memrchr`.

## Integration Points
It integrates reverse raw-memory search coverage into the string test suite, complementing forward `memchr_test.cpp`.

## Risks
Risks include no protected-page boundary checks and mostly small buffer examples. Optional null-check behavior depends on build configuration.

## Test/Build Signals
Build signal: target compiles with signal macros. Test signal: returned pointers identify the last matching byte within the provided size or null for misses.
