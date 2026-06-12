# Research: sources/llvm-project/libc/test/src/unistd/swab_test.cpp

## Purpose
Exercises `swab` byte-pair swapping semantics, including no-op lengths, null pointers for short transfers, even-length swaps, and odd-length trailing-byte handling.

## Important APIs/Data Structures
Primary libc calls under test or setup: `swab`.

## Control Flow
The tests arrange source/destination byte arrays, call `swab` with negative, zero, one, even, and odd lengths, and compare the destination buffer against expected byte-pair output. The declared test cases are `NegativeSizeIsNoOp`, `ZeroSizeIsNoOp`, `SingleByteIsNoOp`, `NullPtrsAreNotDeRefedIfNIsLessThanTwo`, `BytesAreSwappedWithEvenN`, `LastByteIgnoredWithOddN`.

## Dependencies
`"src/unistd/swab.h"`, `"src/string/string_utils.h"`, `"test/UnitTest/Test.h"`.

## Integration Points
Sits in the unistd unit-test layer and integrates the target wrapper with LLVM libc test helpers, errno checking, and host filesystem or process state where required.

## Risks
Filesystem tests can leave stale files or links if cleanup is skipped after a failing assertion.

## Test/Build Signals
Test signal is 6 LLVM libc unit-test cases: `LlvmLibcSwabTest.NegativeSizeIsNoOp`, `LlvmLibcSwabTest.ZeroSizeIsNoOp`, `LlvmLibcSwabTest.SingleByteIsNoOp`, `LlvmLibcSwabTest.NullPtrsAreNotDeRefedIfNIsLessThanTwo`, `LlvmLibcSwabTest.BytesAreSwappedWithEvenN`, `LlvmLibcSwabTest.LastByteIgnoredWithOddN`.
