# Research: sources/llvm-project/clang/test/Analysis/placement-new.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/placement-new.cpp`
Purpose: exhaustive checker suite for `cplusplus.PlacementNew`, validating storage-size and alignment reasoning for stack arrays, heap buffers, globals, offsets, multidimensional arrays, inheritance, and array placement new. Important symbols are many `::new(place) long` forms plus alignment-heavy struct layouts; integration role is ABI-sensitive buffer-size/alignment validation. Risks/study notes: comments record standards/version caveats around placement array new overhead on older MSVC, and several diagnostics purposely report negative/zero remaining size to show raw extent math.
