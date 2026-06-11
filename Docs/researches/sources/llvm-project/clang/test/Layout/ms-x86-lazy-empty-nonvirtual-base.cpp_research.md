# Research: sources/llvm-project/clang/test/Layout/ms-x86-lazy-empty-nonvirtual-base.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-lazy-empty-nonvirtual-base.cpp`
Purpose: tests “lazy” placement of empty nonvirtual bases when a class also contains a vbptr, especially with awkwardly sized leading bases and varying alignments. The many `AA*`/`AB*`/`AC*`/`AD*` families change base size by one byte to watch where an empty `B1` lands, while later structs (`B`..`G`, `AX`..`DX`, `C2`, `JD`) broaden coverage to multiple empties, aligned empties, and polymorphic bases. Integration role: this guards the heuristic that delays empty-base placement until after vbptr/member placement to avoid collisions; study note is that several checks exist solely to pin seemingly odd offsets like 12, 13, 17, or 21.
