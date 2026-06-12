# Research: sources/llvm-project/libc/test/src/strings/CMakeLists.txt

## Purpose
Documents the CMake wiring for the `sources/llvm-project/libc/test/src/strings` test directory, including test-suite targets, subdirectories, source files, and LLVM libc dependency labels.

## Important APIs/Data Structures
- Primary subject: `CMake test declarations`.
- CMake declarations: `add_custom_target(libc-strings-tests`, `add_libc_test(   bcopy_test`, `add_libc_test(   ffs_test`, `add_libc_test(   ffsl_test`, `add_libc_test(   ffsll_test`, `add_libc_test(   index_test`, `add_libc_test(   rindex_test`, `add_libc_test(   strcasecmp_test`, `add_libc_test(   strcasecmp_l_test`, `add_libc_test(   strncasecmp_test`, `add_libc_test(   strncasecmp_l_test`, `add_libc_test(   wide_read_memory_test`, `add_libc_multi_impl_test(bcmp`, `add_libc_multi_impl_test(bzero`.

## Control Flow
CMake executes declaratively: registers tests bcopy_test, ffs_test, ffsl_test, ffsll_test, index_test, rindex_test, strcasecmp_test, strcasecmp_l_test, strncasecmp_test, strncasecmp_l_test, wide_read_memory_test, bcmp, ... plus 1 more

## Dependencies
- CMake dependencies/labels: `libc.src.strings.bcopy`
- CMake dependencies/labels: `LibcMemoryHelpers`
- CMake dependencies/labels: `libc.src.strings.ffs`
- CMake dependencies/labels: `libc.src.strings.ffsl`
- CMake dependencies/labels: `libc.src.strings.ffsll`
- CMake dependencies/labels: `libc.src.strings.index`
- CMake dependencies/labels: `libc.test.src.string.strchr_test_support`
- CMake dependencies/labels: `libc.src.strings.rindex`
- CMake dependencies/labels: `libc.src.strings.strcasecmp`
- CMake dependencies/labels: `libc.hdr.locale_macros`
- CMake dependencies/labels: `libc.src.locale.freelocale`
- CMake dependencies/labels: `libc.src.locale.newlocale`
- CMake dependencies/labels: `libc.src.strings.strcasecmp_l`
- CMake dependencies/labels: `libc.src.strings.strncasecmp`
- CMake dependencies/labels: `libc.src.strings.strncasecmp_l`
- CMake dependencies/labels: `libc.hdr.sys_mman_macros`
- CMake dependencies/labels: `libc.src.string.string_utils`
- CMake dependencies/labels: `libc.src.sys.mman.mmap`
- CMake dependencies/labels: `libc.src.sys.mman.mprotect`
- CMake dependencies/labels: `libc.src.sys.mman.munmap`
- CMake dependencies/labels: `... plus 2 more`

## Integration Points
- Provides aggregate suite target(s): `libc-strings-tests`.

## Risks
- locale-sensitive comparisons are intentionally narrow and may rely on C/POSIX locale behavior.
- String tests are sensitive to exact NUL placement, destination capacity, signed-char ordering, and pointer identity expectations.
- CMake dependency labels must stay synchronized with source includes; stale labels can produce build-only failures even when test code is correct.

## Test/Build Signals
- Defines aggregate target(s) with `add_custom_target`.
- Registers libc tests with `add_libc_test`.
- Registers multi-implementation tests with `add_libc_multi_impl_test`.
