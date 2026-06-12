# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_mem_test.cpp

## Purpose
This gtest file validates ASan interceptors/instrumentation for bulk memory operations: `memset`, `memcpy`, `memmove`, `memcmp`, and conditionally `bcmp`.

## Important APIs/Data Structures
The main templates are `MemSetOOBTestTemplate<T>`, `MemTransferOOBTestTemplate<T, M>`, and `CmpOOBTestCommon<cmpfn>`. Wrapper classes `MemCpyWrapper` and `MemMoveWrapper` normalize transfer calls. `AllocateTwoAdjacentArrays` constructs a large-overflow scenario spanning neighboring heap chunks.

## Control Flow
Each template first performs valid operations, including zero-length edge cases, then uses `EXPECT_DEATH` for left, right, and spanning out-of-bounds accesses. Transfer tests separately verify destination writes and source reads. Comparison tests verify both operands are checked and that null bytes or early byte differences do not hide oversized reads.

## Dependencies
It includes `<string.h>`, optionally `<strings.h>`, `<vector>`, and `asan_test_utils.h`. It depends on helper regex builders such as `RightOOBWriteMessage`, `LeftOOBReadMessage`, and allocation helpers.

## Integration Points
The file is part of `ASAN_INST_TEST_SOURCES`, exercising compiler-instrumented code and ASan's libc interceptor behavior under the normal unit-test harness.

## Risks
`AllocateTwoAdjacentArrays` relies on allocator layout assumptions and can fail if ASan allocator behavior changes. Platform availability of `bcmp` is conditional. Death-test regexes must track report wording.

## Test/Build Signals
Passing tests show ASan catches bulk-operation overreads and overwrites across left and right redzones while permitting valid and zero-length operations.
