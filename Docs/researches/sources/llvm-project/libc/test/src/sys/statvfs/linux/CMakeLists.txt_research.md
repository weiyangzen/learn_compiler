# Research: sources/llvm-project/libc/test/src/sys/statvfs/linux/CMakeLists.txt

## Purpose
Documents the CMake wiring for the `sources/llvm-project/libc/test/src/sys/statvfs/linux` test directory, including test-suite targets, subdirectories, source files, and LLVM libc dependency labels.

## Important APIs/Data Structures
- Primary subject: `CMake test declarations`.
- CMake declarations: `add_custom_target(libc_sys_statvfs_unittests`, `add_libc_unittest(   statvfs_test`, `add_libc_unittest(   fstatvfs_test`.

## Control Flow
CMake executes declaratively: registers tests statvfs_test, fstatvfs_test

## Dependencies
- CMake dependencies/labels: `libc.hdr.sys_stat_macros`
- CMake dependencies/labels: `libc.src.errno.errno`
- CMake dependencies/labels: `libc.src.sys.statvfs.statvfs`
- CMake dependencies/labels: `libc.src.sys.stat.mkdirat`
- CMake dependencies/labels: `libc.src.unistd.rmdir`
- CMake dependencies/labels: `libc.test.UnitTest.ErrnoCheckingTest`
- CMake dependencies/labels: `libc.test.UnitTest.ErrnoSetterMatcher`
- CMake dependencies/labels: `libc.src.sys.statvfs.fstatvfs`
- CMake dependencies/labels: `libc.src.fcntl.open`
- CMake dependencies/labels: `libc.src.unistd.close`

## Integration Points
- Provides aggregate suite target(s): `libc_sys_statvfs_unittests`.

## Risks
- errno expectations can be platform- and kernel-version-sensitive, so failures may indicate wrapper translation or environment differences.
- CMake dependency labels must stay synchronized with source includes; stale labels can produce build-only failures even when test code is correct.

## Test/Build Signals
- Defines aggregate target(s) with `add_custom_target`.
- Registers executable unit tests with `add_libc_unittest`.
