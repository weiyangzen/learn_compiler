# Research: sources/llvm-project/libc/test/src/dirent/CMakeLists.txt

## Purpose
Registers the dirent unit-test suite and ensures testdata is prepared before the dirent runtime test runs.

## Important APIs/Data Structures
Uses add_subdirectory(testdata), add_custom_target(libc_dirent_unittests), and add_libc_unittest for dirent_test with explicit DEPENDS entries.

## Control Flow
CMake first descends into testdata, then creates the suite target, then declares dirent_test with its source and dependency graph.

## Dependencies
Depends on libc dirent implementations, libc errno, CPP string_view, and ErrnoCheckingTest. The testdata subdirectory supplies the files and directories consumed by dirent_test.cpp.

## Integration Points
Integrates the POSIX dirent tests into LLVM libc's unit-test build under libc_dirent_unittests.

## Risks
If testdata is not generated in the working directory expected by the harness, dirent_test.cpp will fail even if the dirent APIs are correct. Missing dependency declarations can also cause incomplete builds in modular libc configurations.

## Test/Build Signals
Build signal is creation of the libc_dirent_unittests target and a linked dirent_test executable with all listed deps.
