# Research: sources/llvm-project/libc/test/src/string/mempcpy_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/string/mempcpy_test.cpp` tests `mempcpy`, the copy routine that returns a pointer one past the copied range.

## Important APIs/Data Structures
The key API is `LIBC_NAMESPACE::mempcpy(void *, const void *, size_t)`. Tests use simple stack buffers and optional null-pointer death checks.

## Control Flow
`Simple` copies a small string and verifies both destination contents and returned end pointer. `ZeroCount` checks that a zero-length copy returns the destination pointer without modifying data. The null-pointer death test is gated by null-check macros.

## Dependencies
Dependencies are `signal_macros`, `src/string/mempcpy.h`, and `Test.h`. CMake links `libc.src.string.mempcpy`.

## Integration Points
It integrates the GNU-style `mempcpy` extension into `libc-string-tests`.

## Risks
Risks include small fixed-size coverage and no overlap behavior, which follows `memcpy`-style undefined overlap rather than `memmove` semantics.

## Test/Build Signals
Build signal: target links the implementation. Test signal: copied bytes and returned pointer offset are correct for nonzero and zero counts.
