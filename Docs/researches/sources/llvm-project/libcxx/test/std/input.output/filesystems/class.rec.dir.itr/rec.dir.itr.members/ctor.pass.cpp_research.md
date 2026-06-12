# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.rec.dir.itr/rec.dir.itr.members/ctor.pass.cpp

## Purpose
Tests construction of `std::filesystem::recursive_directory_iterator` from paths, directory options, and `error_code` overloads.

## Important APIs/Data Structures
`recursive_directory_iterator(path const&)`, `recursive_directory_iterator(path const&, directory_options)`, `recursive_directory_iterator(path const&, error_code&)`, `recursive_directory_iterator(path const&, directory_options, error_code&)`, `directory_options::skip_permission_denied`, and iterator equality.

## Control Flow
The test verifies constructor signatures, opens bad paths, empty directories, regular files, dot directories, symlinks, and permission-denied cases. It checks when construction throws, when it reports through `error_code`, and when skip-permission options produce an end iterator.

## Dependencies
Depends on `<filesystem>`, type traits or iterator headers, assertions, `test_macros.h`, and `filesystem_test_helper.h`; runtime traversal tests require filesystem support and often symlink creation.

## Integration Points
Protects the standard iterator contract for `recursive_directory_iterator`, which is used by range-for, ranges concepts, and filesystem directory traversal algorithms.

## Risks
Constructor behavior depends on platform permissions, symlink handling, and correct distinction between files, directories, and nonexistent paths.

## Test/Build Signals
Lit skips pre-C++17 modes and `no-filesystem` configurations. Passing assertions confirm signatures, iterator state transitions, and expected fixture enumeration.
