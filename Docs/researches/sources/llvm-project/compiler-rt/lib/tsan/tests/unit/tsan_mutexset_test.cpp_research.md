# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/unit/tsan_mutexset_test.cpp

## Purpose
This file tests `MutexSet`, the compact collection of locks held by a thread and attached to reports.

## Important APIs/data structures
It uses `MutexSet`, `MutexSet::Desc`, and helper `Expect` to validate address/id, write flag, epoch, and stack id entries.

## Control flow
Tests add, delete, remove, overflow, and duplicate mutex entries. They verify size changes and descriptor contents after each operation.

## Dependencies
It depends on `tsan_mutexset.h` and gtest.

## Integration points
`MutexSet` is stored on `ThreadState`, replayed from trace lock/unlock events, and copied into report memory operations in `tsan_rtl_report.cpp`.

## Risks
Overflow handling affects report accuracy for code holding many locks. Duplicate add/delete behavior must match lock recursion and unlock semantics.

## Test/build signals
Passing mutex set tests validates lock-set recording used in race reports.
