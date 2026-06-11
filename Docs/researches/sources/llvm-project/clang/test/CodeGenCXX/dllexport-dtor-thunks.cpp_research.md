# Research: sources/llvm-project/clang/test/CodeGenCXX/dllexport-dtor-thunks.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-dtor-thunks.cpp`
Purpose: tests `dllexport` behavior for destructor definitions vs adjustment thunks on MSVC. Important symbols are `test1::B`, exported classes `A/B/C`, and `C::~C()`; checks require real destructor bodies to be exported while certain thunks remain non-exported. Integration role: Windows symbol-visibility correctness for synthesized destructor entry points.
