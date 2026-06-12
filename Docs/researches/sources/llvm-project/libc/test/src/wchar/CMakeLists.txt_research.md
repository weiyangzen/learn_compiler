# Research: sources/llvm-project/libc/test/src/wchar/CMakeLists.txt

## Purpose
Registers the `libc_wchar_unittests` aggregate target and individual `add_libc_test` entries for wide-character APIs, including source files and dependency targets.

## Important APIs/Data Structures
CMake APIs include `add_custom_target(libc_wchar_unittests)` and 54 `add_libc_test` registrations. Dependency entries include headers, libc implementation targets, support libraries, and UnitTest helpers such as `ErrnoCheckingTest`.

## Control Flow
Configuration starts by declaring `libc_wchar_unittests`, then each `add_libc_test` block names one test target, its suite, source file, and dependency list. Registered targets include `wcslen_test`, `wcsnlen_test`, `wcsdup_test`, `btowc_test`, `mbrtowc_test`, `mbsrtowcs_test`, `mbrlen_test`, `mbsnrtowcs_test`, `mbsinit_test`, `wctob_test` and additional wchar API tests.

## Dependencies
Depends on LLVM libc CMake helpers plus declared targets such as `libc.hdr.types.size_t`, `libc.hdr.types.wchar_t`, `libc.src.wchar.wcslen`, `libc.src.wchar.wcsnlen`, `libc.src.wchar.wcsdup`, `libc.include.stdio`, `libc.src.wchar.btowc`, `libc.hdr.errno_macros`, `libc.src.__support.wchar.mbstate`, `libc.src.string.memset`, `libc.src.wchar.mbrtowc`, `libc.hdr.types.mbstate_t`, `libc.test.UnitTest.ErrnoCheckingTest`, `libc.src.wchar.mbsrtowcs`, and more.

## Integration Points
Integrated into the LLVM libc build through `libc_wchar_unittests`; every `add_libc_test` entry becomes an individual test target with explicit libc component dependencies.

## Risks
A missing or stale dependency entry can make a test fail to link even if the source-level test is correct.

## Test/Build Signals
Build signal is successful configuration of `libc_wchar_unittests` and all listed `add_libc_test` targets. The file registers 54 test targets with explicit `DEPENDS` blocks.
