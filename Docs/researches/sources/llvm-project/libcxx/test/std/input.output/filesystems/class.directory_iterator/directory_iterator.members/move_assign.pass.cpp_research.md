# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.directory_iterator/directory_iterator.members/move_assign.pass.cpp

## Purpose
Validates move assignment for `std::filesystem::directory_iterator`, including end-state moves, active-state moves, return value, and self-move behavior.

## Important APIs/Data Structures
`directory_iterator::operator=(directory_iterator&&) noexcept`, end iterator comparisons, traversal helpers, and path collection checks.

## Control Flow
The test moves end and active iterators into other iterator objects, verifies the returned reference is the left-hand side, and includes a self-move scenario to ensure the implementation remains usable.

## Dependencies
Depends on `<filesystem>`, type traits or iterator headers, assertions, `test_macros.h`, and `filesystem_test_helper.h`; runtime traversal tests require filesystem support and often symlink creation.

## Integration Points
Protects the standard iterator contract for `directory_iterator`, which is used by range-for, ranges concepts, and filesystem directory traversal algorithms.

## Risks
Move assignment is vulnerable to handle leaks, double-close bugs, and self-move invalidation.

## Test/Build Signals
Lit skips pre-C++17 modes and `no-filesystem` configurations. Passing assertions confirm signatures, iterator state transitions, and expected fixture enumeration.
