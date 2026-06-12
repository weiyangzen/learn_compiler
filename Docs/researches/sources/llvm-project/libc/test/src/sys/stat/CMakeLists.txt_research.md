# Research: sources/llvm-project/libc/test/src/sys/stat/CMakeLists.txt

## Purpose
Documents the CMake wiring for the `sources/llvm-project/libc/test/src/sys/stat` test directory, including test-suite targets, subdirectories, source files, and LLVM libc dependency labels.

## Important APIs/Data Structures
- Primary subject: `CMake test declarations`.
- CMake declarations: `add_custom_target(libc_sys_stat_unittests`, `add_subdirectory(testdata`, `add_libc_unittest(   chmod_test`, `add_libc_unittest(   fchmodat_test`, `add_libc_unittest(   fchmod_test`, `add_libc_unittest(   mkdirat_test`, `add_libc_unittest(   stat_test`, `add_libc_unittest(   lstat_test`, `add_libc_unittest(   fstat_test`, `add_libc_unittest(   utimensat_test`.

## Control Flow
CMake executes declaratively: adds subdirectories testdata; registers tests chmod_test, fchmodat_test, fchmod_test, mkdirat_test, stat_test, lstat_test, fstat_test, utimensat_test

## Dependencies
- CMake dependencies/labels: `libc.hdr.fcntl_macros`
- CMake dependencies/labels: `libc.include.sys_stat`
- CMake dependencies/labels: `libc.src.errno.errno`
- CMake dependencies/labels: `libc.src.fcntl.open`
- CMake dependencies/labels: `libc.src.sys.stat.chmod`
- CMake dependencies/labels: `libc.src.unistd.close`
- CMake dependencies/labels: `libc.src.unistd.write`
- CMake dependencies/labels: `libc.test.UnitTest.ErrnoCheckingTest`
- CMake dependencies/labels: `libc.test.UnitTest.ErrnoSetterMatcher`
- CMake dependencies/labels: `libc.src.sys.stat.fchmodat`
- CMake dependencies/labels: `libc.src.sys.stat.fchmod`
- CMake dependencies/labels: `libc.hdr.sys_stat_macros`
- CMake dependencies/labels: `libc.src.sys.stat.mkdirat`
- CMake dependencies/labels: `libc.src.unistd.rmdir`
- CMake dependencies/labels: `libc.src.sys.stat.stat`
- CMake dependencies/labels: `libc.src.unistd.unlink`
- CMake dependencies/labels: `libc.src.sys.stat.lstat`
- CMake dependencies/labels: `libc.src.sys.stat.fstat`
- CMake dependencies/labels: `libc.hdr.types.struct_timespec`
- CMake dependencies/labels: `libc.src.sys.stat.utimensat`
- CMake dependencies/labels: `... plus 1 more`

## Integration Points
- Provides aggregate suite target(s): `libc_sys_stat_unittests`.
- Bridges to child directories: `testdata`.

## Risks
- errno expectations can be platform- and kernel-version-sensitive, so failures may indicate wrapper translation or environment differences.
- CMake dependency labels must stay synchronized with source includes; stale labels can produce build-only failures even when test code is correct.

## Test/Build Signals
- Defines aggregate target(s) with `add_custom_target`.
- Registers executable unit tests with `add_libc_unittest`.
