# Research: sources/llvm-project/clang/test/CodeGenCXX/derived-cast.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/derived-cast.cpp`
Purpose: regression for static downcast from a secondary base pointer to the most-derived object. Important symbols are `A`, `B::getAsA`, `X : A, B`; check asserts a negative GEP offset is used to recover the enclosing `X` from `B*`. Risk: multiple-inheritance offset math is the whole point.
