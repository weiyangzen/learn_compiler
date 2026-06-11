# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-in-container-span-construct.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-in-container-span-construct.cpp`
Purpose: checks `-Wunsafe-buffer-usage-in-container` for the two-parameter `std::span` constructors that can mismatch pointer/iterator and bound. Important coverage includes pointer+size forms, begin+end iterator forms, safe recognizers (`&X,1`, `std::addressof`, `new[]` extent matches, arrays, some alloc_size calls, container begin/end pairs), unsafe mismatches, unsupported complex cases, pragma-based warning suppression, and constructor/field-initializer behavior. Integration role is container-specific policy layered on top of unsafe-buffer analysis. Study note: this file encodes a lot of pattern-based reasoning rather than general proof of bounds equivalence.
