# Research: sources/llvm-project/libcxx/include/__filesystem/recursive_directory_iterator.h

## Purpose
This header declares `std::filesystem::recursive_directory_iterator`, the input iterator that traverses directory trees depth-first.

## Important APIs/Data Structures
The iterator stores `shared_ptr<__shared_imp> __imp_` for traversal state and `bool __rec_` for whether recursion is pending. Public APIs include constructors, dereference, increment, post-increment proxy, `increment(error_code&)`, `options`, `depth`, `pop`, `recursion_pending`, and `disable_recursion_pending`.

## Control Flow
Inline constructors delegate to an exported constructor. Dereference, recursion attempts, advance, increment, and pop are exported/out-of-line. Equality compares shared implementation pointers; a default iterator is the end sentinel. `disable_recursion_pending` only flips the local recursion flag.

## Dependencies
It depends on directory entries/options, path, iterator traits, `shared_ptr`, C++20 ranges customization, error codes, and move utilities.

## Integration Points
It uses `directory_entry` and `__dir_element_proxy`, supports range-for through free `begin`/`end`, and is marked as borrowed range/view in C++20.

## Risks
Shared input-iterator state means copies are not independent traversals. Recursion control must coordinate `__rec_` with out-of-line stack state. Permission and symlink options are implemented elsewhere.

## Test/Build Signals
Tests should cover depth tracking, `pop`, disabling recursion, symlink following, permission-denied behavior, post-increment proxy, self-move assignment, end comparisons, and ranges traits.
