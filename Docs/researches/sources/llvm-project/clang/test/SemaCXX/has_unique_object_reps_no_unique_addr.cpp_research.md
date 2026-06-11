# Research: sources/llvm-project/clang/test/SemaCXX/has_unique_object_reps_no_unique_addr.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/has_unique_object_reps_no_unique_addr.cpp`
Purpose: verifies the trait behavior when `[[no_unique_address]]` lets empty members overlap storage or reuse tail padding. Symbols/config: `Empty`, structs `A`, `B`, `C`, and namespace `TailPaddingReuse`. Dependencies/integration: C++20 trait regression focused on layout optimization effects. Risks/study: `C` shows that multiple overlapping empty subobjects can destroy uniqueness even when each member alone would be harmless.
