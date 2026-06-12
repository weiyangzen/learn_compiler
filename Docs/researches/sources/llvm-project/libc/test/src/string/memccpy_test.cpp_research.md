# Research: sources/llvm-project/libc/test/src/string/memccpy_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/string/memccpy_test.cpp` tests `memccpy`, including return-pointer semantics when the stop byte is or is not copied.

## Important APIs/Data Structures
The important API is `LIBC_NAMESPACE::memccpy(void *, const void *, int, size_t)`. The local fixture uses `cpp::span` over small buffers to verify copied bytes and untouched trailing storage.

## Control Flow
Each test calls a helper scenario with source, destination, target byte, and count. Cases cover zero or one/two byte copies, stop byte present at the beginning, and stop byte absent so the function returns null and copies the requested count.

## Dependencies
Dependencies are `CPP/span`, `src/string/memccpy.h`, `Test.h`, and `<stddef.h>`. CMake links `libc.src.string.memccpy`.

## Integration Points
It integrates the GNU/POSIX-style memory-copy-until-byte routine into `libc-string-tests`.

## Risks
Risks include only small buffers and no protected-page overread checks. The test emphasizes correctness of return value and untouched bytes rather than wide vectorized access behavior.

## Test/Build Signals
Build signal: the target links `memccpy`. Test signal: destination bytes, null/non-null return pointer, and trailing untouched bytes match each scenario.
