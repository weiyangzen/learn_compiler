# Research: sources/llvm-project/libc/test/src/string/memory_utils/memory_check_utils.h

## Purpose
`sources/llvm-project/libc/test/src/string/memory_utils/memory_check_utils.h` supplies reusable conformance helpers for memory operation tests such as `memcpy`, `memset`, `memcmp`, `bcmp`, and `memmove`.

## Important APIs/Data Structures
Important data structures are `PoisonedBuffer`, `Buffer`, and `Aligned`. Important APIs include `Randomize`, `ReferenceCopy`, `IsEqual`, `CheckMemcpy`, `CheckMemset`, `CheckBcmp`, `CheckMemcmp`, `Checksum`, and two overloads of `CheckMemmove`.

## Control Flow
`Buffer` allocates extra space, aligns or misaligns the exposed span, and uses ASAN poisoning/unpoisoning to catch out-of-bounds access when available. Check helpers randomize or copy spans, invoke a templated implementation adapter, and validate equality, fill bytes, comparison sign, or memmove checksum preservation.

## Dependencies
Dependencies are `stdint_proxy`, `CPP/span`, `libc_assert`, config and sanitizer macros, `src/string/memory_utils/utils.h`, `<stddef.h>`, and `<stdlib.h>` for allocation.

## Integration Points
It integrates public string tests and `op_tests.cpp` with a common span-based semantic oracle, allowing raw libc APIs and internal operation templates to share the same validation logic.

## Risks
Risks include deterministic pseudo-random data that is not exhaustive and checksum-based memmove validation that can theoretically collide. ASAN poisoning only helps in sanitizer builds.

## Test/Build Signals
Build signal: headers instantiate for the requested function adapters. Test signal: callers' size sweeps return true for copy, set, compare, and move semantics across aligned and misaligned spans.
