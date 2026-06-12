# Research: sources/llvm-project/libc/fuzzing/__support/weak_avl_fuzz.cpp

## Purpose
Fuzzes LLVM libc weak AVL tree operations using two trees with opposite ordering comparators.

## Important APIs/data structures
Defines an `AVLTree` wrapper over `WeakAVLNode<int>`, normal and reversed comparators, and actions for find, erase, and find-or-insert.

## Control flow
The custom mutator truncates payloads to whole action records. The fuzzer iterates records of one action byte plus one integer key, applies the action to both trees, and traps if results diverge or postconditions fail.

## Dependencies
Depends on `weak_avl.h`, `cpp::optional`, `ENTRY` type header, and bit utilities.

## Integration points
Registered as `weak_avl_fuzz` in the support fuzzing CMake file.

## Risks
The reversed comparator path is intended to expose ordering assumptions; mismatches may indicate comparator-sensitive balancing or lookup bugs. Input keys are copied with builtin memcpy from fuzzer bytes.

## Test/build signals
Running under libFuzzer should trap on divergent find/erase/insert behavior or failed postconditions after operations.
