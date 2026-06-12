# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_list_test.cpp

## Purpose
This test validates the sanitizer `IntrusiveList` implementation used for low-overhead runtime queues.

## Important APIs/Data Structures
It defines a minimal `ListItem` with a `next` link and aliases `IntrusiveList<ListItem>` to `List`. APIs under test include `clear`, `push_back`, `push_front`, `pop_front`, `front`, `back`, `size`, `empty`, `extract`, `append_front`, `append_back`, and `CheckConsistency`.

## Control Flow
Helper functions construct and destructively verify list order. Tests cover empty and singleton operations, front/back insertion, extraction of ranges, append from empty/non-empty lists, and static-list zero initialization.

## Dependencies
The file depends on `sanitizer_list.h` and GoogleTest; assertions use sanitizer `CHECK` macros exposed through included runtime headers.

## Integration Points
Intrusive lists are used in allocator and runtime bookkeeping where nodes own their link fields and heap allocation is avoided.

## Risks
The verification helper consumes the list while checking it, so each scenario must rebuild state explicitly. The test does not cover concurrent list access.

## Test/Build Signals
Passing confirms basic intrusive singly-linked list ordering, size accounting, append/extract semantics, and static initialization behavior.
