# Research: sources/llvm-project/libc/test/src/string/memcmp_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/string/memcmp_test.cpp` tests LLVM libc's `memcmp` for basic lexical ordering and a randomized size sweep.

## Important APIs/Data Structures
The key API is `LIBC_NAMESPACE::memcmp(const void *, const void *, size_t) -> int`. The local `Adaptor` maps span-based helper calls to the raw pointer API, and `memory_check_utils.h` supplies randomized buffers and `CheckMemcmp`.

## Control Flow
Tests cover zero-size comparison, identical pointers, less-than and greater-than lexical differences, a regression case named `Issue77080`, a size sweep up to 400 bytes, and optional null-pointer death behavior.

## Dependencies
Dependencies are `signal_macros`, `memory_utils/memory_check_utils.h`, config macros, `src/string/memcmp.h`, `Test.h`, and `TestLogger.h`. CMake links `libc.src.string.memcmp` through the string test manifest.

## Integration Points
It integrates public `memcmp` with the shared memory-utils conformance harness used by several memory functions.

## Risks
Risks include randomized deterministic content rather than exhaustive byte pairs. The size sweep checks sign correctness against `__builtin_memcmp` but not exact magnitude, which matches the C contract.

## Test/Build Signals
Build signal: target compiles with the memory helper. Test signal: zero/equal/order cases, regression input, randomized size sweep, and optional null death test all pass.
