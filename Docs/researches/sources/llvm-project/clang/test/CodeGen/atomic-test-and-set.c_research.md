# Research: sources/llvm-project/clang/test/CodeGen/atomic-test-and-set.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/atomic-test-and-set.c`
Purpose: exhaustively checks `__atomic_clear` and `__atomic_test_and_set` ordering lowering on AArch64, including dynamic-order switches and odd pointer types. Important symbols are `clear_*`, `test_and_set_*`, array/incomplete/void/int cases; the file proves these intrinsics always operate on the first byte while honoring pointee alignment when known. Integration role is atomic intrinsic IR mapping; risks are invalid order selection, wrong byte-sized access alignment, or mishandling incomplete/void pointers.
