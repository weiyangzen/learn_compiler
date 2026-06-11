# Research: sources/llvm-project/clang/test/CodeGenCXX/no-unique-address.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/no-unique-address.cpp`
Purpose: runtime-initialization and access test for `[[no_unique_address]]` fields, including overlapping empty members, packed/padded members, TBAA on later-declared fields, non-trivial init, and placement new on tuples with zero-sized boxes. Important symbols are `B/E/HasEmpty/HasEmptyDuplicates/FieldOverlap/LaterDeclaredFieldHasLowerOffset`, `_box<T>`, and `placement_new_struct()`. Dependencies/integration: C++20 layout plus global initializer emission and alias analysis metadata. Risks/study notes: especially useful for seeing that zero-sized fields affect offsets/reference identity without necessarily appearing in LLVM storage.
