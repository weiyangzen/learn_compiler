# Research: sources/llvm-project/libc/test/src/dirent/testdata/CMakeLists.txt

## Purpose

`sources/llvm-project/libc/test/src/dirent/testdata/CMakeLists.txt` creates the directory fixtures used by `dirent_test.cpp`. It materializes two regular files and two directories in the current binary directory so directory-stream tests can observe known entries.

## Important APIs/Data Structures

- `file(TOUCH ...)` creates `file1.txt` and `file2.txt`.
- `file(MAKE_DIRECTORY ...)` creates `dir1` and `dir2`.
- The generated paths live under `${CMAKE_CURRENT_BINARY_DIR}`.

## Control Flow

When the parent dirent CMake file calls `add_subdirectory(testdata)`, this file runs four CMake file commands. The commands create the two file entries and two directory entries before the runtime test resolves its `testdata` paths.

## Dependencies

The file has no C++ dependencies. It depends only on CMake processing from the parent dirent test directory and on write access to the build tree's current binary directory.

## Integration Points

`dirent_test.cpp` uses `libc_make_test_file_path` to open the generated testdata directory and scan for known entries. This fixture file therefore supplies the observable filesystem state for `opendir` and `readdir` checks.

## Risks

If the parent stops adding this subdirectory, `dirent_test.cpp` can compile but fail at runtime because the expected files or directories are absent. Renaming or removing any generated entry also risks breaking presence checks in the test source.

## Test/Build Signals

Successful CMake configuration should create `file1.txt`, `file2.txt`, `dir1`, and `dir2` in the build-tree testdata directory. Runtime success in `dirent_test` confirms those fixtures are discoverable through the directory APIs.
