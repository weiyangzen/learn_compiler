# Research: sources/llvm-project/libc/test/src/fcntl/openat_test.cpp

## Purpose
Verifies openat can open a file relative to an open directory descriptor and reports expected errors for a missing path from AT_FDCWD.

## Important APIs/Data Structures
Uses open, openat, read, close, O_DIRECTORY, O_RDONLY, AT_FDCWD, ErrnoCheckingTest, and ErrnoSetterMatcher.

## Control Flow
OpenAndReadTest opens the testdata directory, opens openat.test relative to that descriptor, reads the expected number of bytes into a buffer, and closes both descriptors. FailTest expects ENOENT when opening openat.test from the current working directory.

## Dependencies
Depends on the fcntl testdata CMake file that generates openat.test with content, plus libc open/openat/read/close and errno matchers.

## Integration Points
Registered by fcntl/CMakeLists.txt in libc_fcntl_unittests and uses generated testdata from the sibling subdirectory.

## Risks
The test validates read size but not buffer contents, so content corruption with the same length would not be detected. Runtime working-directory assumptions affect the negative path.

## Test/Build Signals
Runtime signal is successful directory-relative open/read/close and Fails(ENOENT) for AT_FDCWD on the bare file name.
