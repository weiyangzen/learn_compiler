# Research: sources/llvm-project/clang/test/Modules/Inputs/merge-vtable-codegen/b.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/merge-vtable-codegen/b.h`
Includes `a.h`, defines `class B : virtual public A`, function `b(A*)` calling `p->x()` and instantiating `B`. Role is forcing vtable offset computation.
