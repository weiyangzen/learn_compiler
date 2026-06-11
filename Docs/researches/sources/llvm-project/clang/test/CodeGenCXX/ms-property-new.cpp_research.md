# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-property-new.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-property-new.cpp`
Purpose: tests interaction of `__declspec(property)` getter expressions with placement `new` arguments, including array-indexed properties and template properties. Key symbols are `S::x`, `S::y[]`, `TS<double>::t`, `TS<double>::r[]`, and `S::operator new(size_t,int)`. Dependencies/integration: MS property syntax lowering plus overload call formation. Risks/study notes: all checks are about evaluating property getters first and passing converted results into `operator new`.
