# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.rec.dir.itr/rec.dir.itr.members/copy_assign.pass.cpp

## Purpose
Validates copy assignment for `std::filesystem::recursive_directory_iterator`, including assignment to and from end iterators.

## Important APIs/Data Structures
`recursive_directory_iterator::operator=(recursive_directory_iterator const&)`, default end iterator state, dereference, increment, equality, and test helpers that collect directory entry paths.

## Control Flow
The test checks the assignment signature, assigns active iterators into end iterators and vice versa, verifies assignment returns `*this`, and confirms copied active iterators enumerate the expected test tree.

## Dependencies
Depends on `<filesystem>`, type traits or iterator headers, assertions, `test_macros.h`, and `filesystem_test_helper.h`; runtime traversal tests require filesystem support and often symlink creation.

## Integration Points
Protects the standard iterator contract for `recursive_directory_iterator`, which is used by range-for, ranges concepts, and filesystem directory traversal algorithms.

## Risks
Copy assignment can leak directory handles, mishandle self-assignment, or leave the destination in a partially advanced state.

## Test/Build Signals
Lit skips pre-C++17 modes and `no-filesystem` configurations. Passing assertions confirm signatures, iterator state transitions, and expected fixture enumeration.
