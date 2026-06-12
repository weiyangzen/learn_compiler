# Research: sources/llvm-project/libc/test/src/errno/CMakeLists.txt

## Purpose
Registers errno tests only for configurations where LLVM libc full-build host support is available.

## Important APIs/Data Structures
Uses an early return when not LLVM_LIBC_FULL_BUILD or when targeting GPU, then add_custom_target and add_libc_unittest for errno_test.

## Control Flow
Unsupported build configurations exit immediately; supported builds create libc_errno_unittests and attach errno_test.cpp with errno and ErrnoCheckingTest dependencies.

## Dependencies
Depends on libc.src.errno.errno and libc.test.UnitTest.ErrnoCheckingTest.

## Integration Points
Places errno_test in the full-build libc errno unit-test suite while avoiding targets that cannot provide normal host errno semantics.

## Risks
The guard means the test can silently be absent in partial or GPU builds. Changes to errno support need separate coverage for those configurations.

## Test/Build Signals
Build signal is creation of libc_errno_unittests and a linked errno_test only when the guard permits it.
