# Research: sources/llvm-project/clang/test/Layout/ms-x86-empty-virtual-base.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-empty-virtual-base.cpp`
Purpose: large regression suite for empty virtual-base placement under MS layout, including many combinations of aligned empty vbases, non-empty vbases, vftable-bearing vbases, and strongly aligned complete objects. Key symbols span `A`..`V`, `T3`, and `Q0D`; checks emphasize exact spacing between vbptr, data members, and virtual bases, plus where empty virtual bases can share offsets with non-empty virtual bases. Integration role: this is a comprehensive ABI guard for MS virtual inheritance; risk is very high because it combines empty-base rules, alignment, and virtual-base ordering.
