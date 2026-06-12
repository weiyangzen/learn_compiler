# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.directory_iterator/directory_iterator.members/increment.pass.cpp

## Purpose
Validates increment operations for `std::filesystem::directory_iterator` during single-directory traversal.

## Important APIs/Data Structures
`directory_iterator::operator++()`, postfix increment, `directory_iterator::increment(error_code&)`, dereference, `directory_options`, and filesystem fixtures with directories, files, symlinks, and permission changes.

## Control Flow
The test checks increment signatures, walks known directory structures with prefix, postfix, and explicit `increment`, and verifies end-state transitions. Recursive coverage also checks symlink-following, permission-denied recursion, and regressions involving directory replacement during traversal.

## Dependencies
Depends on `<filesystem>`, type traits or iterator headers, assertions, `test_macros.h`, and `filesystem_test_helper.h`; runtime traversal tests require filesystem support and often symlink creation.

## Integration Points
Protects the standard iterator contract for `directory_iterator`, which is used by range-for, ranges concepts, and filesystem directory traversal algorithms.

## Risks
Increment drives the core traversal state machine and can skip entries, recurse incorrectly, mishandle errors, or dereference invalid cached entries.

## Test/Build Signals
Lit skips pre-C++17 modes and `no-filesystem` configurations. Passing assertions confirm signatures, iterator state transitions, and expected fixture enumeration.
