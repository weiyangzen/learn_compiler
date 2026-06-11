# Research: sources/llvm-project/clang/test/CodeCompletion/offsetof.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/offsetof.cpp`
Detailed `__builtin_offsetof` completion suite for record fields, nested records, arrays, references, inherited members, anonymous unions/structs, `using` shadows, and bit-field filtering. Key study notes are that methods must never appear, indirect fields from anonymous members should, and bit-fields are excluded because they are invalid `offsetof` designators.
