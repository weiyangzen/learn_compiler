# Research: sources/llvm-project/libc/test/src/sys/stat/chmod_test.cpp

## Purpose
Documents the LLVM libc unit test for `chmod, open, close, write`. The file verifies Linux/POSIX syscall wrapper behavior, errno propagation, and resource lifecycle handling through concrete assertions against `LIBC_NAMESPACE` entry points.

## Important APIs/Data Structures
- Primary subject: `chmod, open, close, write`.
- Test cases: `LlvmLibcChmodTest.ChangeAndOpen`, `LlvmLibcChmodTest.NonExistentFile`.
- Fixtures/helpers/data structures: `LlvmLibcChmodTest LIBC_NAMESPACE::testing::ErrnoCheckingTest`, `chmod. We test that chmod actually succeeded by
  // trying to open the file for writing and failing.
  constexpr const char *TEST_FILE "testdata/chmod.test"`.
- Important invoked APIs/macros: `LIBC_NAMESPACE::chmod`, `LIBC_NAMESPACE::open`, `LIBC_NAMESPACE::close`, `LIBC_NAMESPACE::write`.

## Control Flow
The test binary runs independent cases: LlvmLibcChmodTest.ChangeAndOpen, LlvmLibcChmodTest.NonExistentFile. Each case builds local inputs, invokes the target API, and checks return values, modified buffers, errno, or side effects.

## Dependencies
- Includes: `src/fcntl/open.h`, `src/sys/stat/chmod.h`, `src/unistd/close.h`, `src/unistd/write.h`, `test/UnitTest/ErrnoCheckingTest.h`, `test/UnitTest/ErrnoSetterMatcher.h`, `test/UnitTest/Test.h`, `hdr/fcntl_macros.h`, `sys/stat.h`.
- Direct target/helper calls: `LIBC_NAMESPACE::chmod`, `LIBC_NAMESPACE::open`, `LIBC_NAMESPACE::close`, `LIBC_NAMESPACE::write`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/sys/stat`.

## Risks
- errno expectations can be platform- and kernel-version-sensitive, so failures may indicate wrapper translation or environment differences.
- file descriptor lifecycle is a risk because leaked descriptors can affect later tests.

## Test/Build Signals
- Assertion surface: ASSERT_THAT, EXPECT_THAT, ASSERT_ERRNO_SUCCESS, ASSERT_EQ, EXPECT_EQ, ASSERT_GT, EXPECT_GT.
- Uses `ErrnoCheckingTest` so errno success/failure is part of the signal.
- Uses `ErrnoSetterMatcher` `Succeeds`/`Fails` matchers for return-value and errno validation.
