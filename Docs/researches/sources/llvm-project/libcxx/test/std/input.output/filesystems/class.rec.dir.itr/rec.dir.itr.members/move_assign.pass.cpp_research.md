# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.rec.dir.itr/rec.dir.itr.members/move_assign.pass.cpp

## Purpose
This test covers `std::filesystem::recursive_directory_iterator` move_assign behavior. It checks iterator state transitions, recursion control, end-iterator interaction, and range integration using temporary directory trees with symlinks.

Standard synopsis cues from the file: `<filesystem>` `class recursive_directory_iterator` `recursive_directory_iterator& operator=(recursive_directory_iterator const&);`.

## Important APIs/data structures
Important APIs/data structures include local test routines `createInterestingIterator`, `createDifferentInterestingIterator`, `test_assignment_signature`, `test_move_to_end_iterator`, `test_move_from_end_iterator`, `test_move_valid_iterator`, `test_returns_reference_to_self`, `test_self_move`, `main`; type aliases or typedefs including `namespace fs`, `D = recursive_directory_iterator`.

## Control flow
The file constructs iterator fixtures, runs focused helpers (`createInterestingIterator`, `createDifferentInterestingIterator`, `test_assignment_signature`, `test_move_to_end_iterator`, `test_move_from_end_iterator`, `test_move_valid_iterator`, `test_returns_reference_to_self`, `test_self_move`, `main`), and advances, pops, copies, moves, or ranges over iterators while checking equality to end iterators and recursion state.

## Dependencies
direct includes `<filesystem>`, `<type_traits>`, `<set>`, `<cassert>`, `"test_macros.h"`, `"filesystem_test_helper.h"`; libc++ filesystem test fixtures such as `scoped_test_env`, `static_test_env`, `GetTestEC`, and file/symlink helpers; libc++ test macros for dialect, exception, wide-character, and noexcept checks; host filesystem capabilities declared by lit features such as symlink, thread, Linux, long-test, or no-filesystem gates.

## Integration points
It integrates with the recursive-directory-iterator member and non-member test directories, covering behavior that directory traversal algorithms and range-for clients rely on.

## Risks
results can vary across platforms because symlinks, device files, permissions, procfs, timestamps, and path syntax have host-specific behavior; the test must distinguish an operation returning `false`, clearing an error code, and throwing `filesystem_error` with the correct path payload.

## Test/build signals
lit directives: REQUIRES: can-create-symlinks; UNSUPPORTED: c++03, c++11, c++14; UNSUPPORTED: no-filesystem; 36 assertion-style checks in 177 source lines; passing run requires the declared filesystem features and successful cleanup of temporary test roots.
