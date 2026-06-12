# Research: sources/llvm-project/libc/test/src/sys/select/CMakeLists.txt

## Purpose
Documents the CMake wiring for the `sources/llvm-project/libc/test/src/sys/select` test directory, including test-suite targets, subdirectories, source files, and LLVM libc dependency labels.

## Important APIs/Data Structures
- Primary subject: `CMake test declarations`.
- CMake declarations: `add_custom_target(libc_sys_select_unittests`, `add_libc_unittest(   select_ui_test`, `add_libc_unittest(   select_failure_test`, `add_subdirectory(testdata`.

## Control Flow
CMake executes declaratively: adds subdirectories testdata; registers tests select_ui_test, select_failure_test

## Dependencies
- CMake dependencies/labels: `libc.include.unistd`
- CMake dependencies/labels: `libc.src.errno.errno`
- CMake dependencies/labels: `libc.src.sys.select.select`
- CMake dependencies/labels: `libc.src.unistd.read`
- CMake dependencies/labels: `libc.test.UnitTest.ErrnoCheckingTest`
- CMake dependencies/labels: `libc.test.UnitTest.ErrnoSetterMatcher`

## Integration Points
- Provides aggregate suite target(s): `libc_sys_select_unittests`.
- Bridges to child directories: `testdata`.

## Risks
- errno expectations can be platform- and kernel-version-sensitive, so failures may indicate wrapper translation or environment differences.
- CMake dependency labels must stay synchronized with source includes; stale labels can produce build-only failures even when test code is correct.

## Test/Build Signals
- Defines aggregate target(s) with `add_custom_target`.
- Registers executable unit tests with `add_libc_unittest`.
