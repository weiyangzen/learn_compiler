# Research: sources/llvm-project/libc/test/src/fcntl/testdata/CMakeLists.txt

## Purpose

`sources/llvm-project/libc/test/src/fcntl/testdata/CMakeLists.txt` creates the static fixture file used by the fcntl `openat` test. It generates `openat.test` with known text content in the build tree.

## Important APIs/Data Structures

- `file(GENERATE OUTPUT openat.test CONTENT "openat test")` is the only command.
- The generated file name is `openat.test`.
- The expected content is the literal string `openat test`.

## Control Flow

When the parent fcntl CMake file calls `add_subdirectory(testdata)`, CMake processes this file and schedules generation of `openat.test`. The runtime `openat_test.cpp` can then open that file relative to a directory descriptor and read its contents.

## Dependencies

The file has no C++ dependencies and declares no test target. It depends only on CMake's `file(GENERATE ...)` support and inclusion from the parent fcntl test directory.

## Integration Points

`openat_test.cpp` integrates with this fixture by resolving the `testdata` directory, opening `openat.test` through `openat`, and checking the readable content. The parent fcntl CMake file supplies the suite and implementation dependencies.

## Risks

If this generated file is missing, renamed, or has different content, `openat` success and read-content assertions can fail even when the implementation is correct. Because `file(GENERATE)` writes in the build tree, path resolution must match the runtime `libc_make_test_file_path` layout.

## Test/Build Signals

Successful configuration should produce an `openat.test` fixture containing `openat test`. Runtime success in `openat_test` confirms the fixture is reachable through descriptor-relative opening and readable through LLVM libc `read`.
