# Research: sources/llvm-project/libc/test/src/sys/epoll/linux/CMakeLists.txt

## Purpose
Documents the CMake wiring for the `sources/llvm-project/libc/test/src/sys/epoll/linux` test directory, including test-suite targets, subdirectories, source files, and LLVM libc dependency labels.

## Important APIs/Data Structures
- Primary subject: `CMake test declarations`.
- CMake declarations: `add_custom_target(libc_sys_epoll_unittests`, `add_libc_unittest(   epoll_create_test`, `add_libc_unittest(   epoll_create1_test`, `add_libc_unittest(   epoll_ctl_test`, `add_libc_unittest(   epoll_wait_test`, `add_libc_unittest(   epoll_pwait_test`, `add_libc_unittest(   epoll_pwait2_test`.

## Control Flow
CMake executes declaratively: registers tests epoll_create_test, epoll_create1_test, epoll_ctl_test, epoll_wait_test, epoll_pwait_test, epoll_pwait2_test

## Dependencies
- CMake dependencies/labels: `libc.include.sys_epoll`
- CMake dependencies/labels: `libc.src.errno.errno`
- CMake dependencies/labels: `libc.src.sys.epoll.epoll_create`
- CMake dependencies/labels: `libc.src.unistd.close`
- CMake dependencies/labels: `libc.test.UnitTest.ErrnoCheckingTest`
- CMake dependencies/labels: `libc.test.UnitTest.ErrnoSetterMatcher`
- CMake dependencies/labels: `libc.hdr.sys_epoll_macros`
- CMake dependencies/labels: `libc.src.sys.epoll.epoll_create1`
- CMake dependencies/labels: `libc.hdr.types.struct_epoll_event`
- CMake dependencies/labels: `libc.src.sys.epoll.epoll_ctl`
- CMake dependencies/labels: `libc.src.unistd.pipe`
- CMake dependencies/labels: `libc.src.sys.epoll.epoll_wait`
- CMake dependencies/labels: `libc.src.sys.epoll.epoll_pwait`
- CMake dependencies/labels: `libc.hdr.types.struct_timespec`
- CMake dependencies/labels: `libc.src.sys.epoll.epoll_pwait2`

## Integration Points
- Provides aggregate suite target(s): `libc_sys_epoll_unittests`.

## Risks
- errno expectations can be platform- and kernel-version-sensitive, so failures may indicate wrapper translation or environment differences.
- CMake dependency labels must stay synchronized with source includes; stale labels can produce build-only failures even when test code is correct.

## Test/Build Signals
- Defines aggregate target(s) with `add_custom_target`.
- Registers executable unit tests with `add_libc_unittest`.
