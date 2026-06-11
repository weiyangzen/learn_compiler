# Research: sources/llvm-project/clang/test/SemaCXX/warn-final-dtor-non-final-class.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-final-dtor-non-final-class.cpp`
Purpose: tests `-Wfinal-dtor-non-final-class`, where a final destructor effectively makes the class non-inheritable. Key artifacts are class `B` with expected note/fix-it to mark the class `final`, plus a `FileCheck` parseable-fixit assertion; risk is diagnostic/fix-it drift rather than semantic ambiguity.
