# Research: sources/llvm-project/libc/test/src/sys/sendfile/CMakeLists.txt

## Purpose
Documents the CMake wiring for the `sources/llvm-project/libc/test/src/sys/sendfile` test directory, including test-suite targets, subdirectories, source files, and LLVM libc dependency labels.

## Important APIs/Data Structures
- Primary subject: `CMake test declarations`.
- CMake declarations: `add_custom_target(libc_sys_sendfile_unittests`, `add_subdirectory(testdata`, `add_libc_unittest(   sendfile_test`.

## Control Flow
CMake executes declaratively: adds subdirectories testdata; registers tests sendfile_test

## Dependencies
- CMake dependencies/labels: `libc.hdr.fcntl_macros`
- CMake dependencies/labels: `libc.include.sys_stat`
- CMake dependencies/labels: `libc.src.errno.errno`
- CMake dependencies/labels: `libc.src.fcntl.open`
- CMake dependencies/labels: `libc.src.sys.sendfile.sendfile`
- CMake dependencies/labels: `libc.src.unistd.close`
- CMake dependencies/labels: `libc.src.unistd.read`
- CMake dependencies/labels: `libc.src.unistd.unlink`
- CMake dependencies/labels: `libc.src.unistd.write`
- CMake dependencies/labels: `libc.test.UnitTest.ErrnoCheckingTest`
- CMake dependencies/labels: `libc.test.UnitTest.ErrnoSetterMatcher`

## Integration Points
- Provides aggregate suite target(s): `libc_sys_sendfile_unittests`.
- Bridges to child directories: `testdata`.

## Risks
- errno expectations can be platform- and kernel-version-sensitive, so failures may indicate wrapper translation or environment differences.
- CMake dependency labels must stay synchronized with source includes; stale labels can produce build-only failures even when test code is correct.

## Test/Build Signals
- Defines aggregate target(s) with `add_custom_target`.
- Registers executable unit tests with `add_libc_unittest`.
