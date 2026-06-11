# Research: sources/llvm-project/clang/test/FixIt/fixit-cxx0x-attributes.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-cxx0x-attributes.cpp`
Checks relocation fix-its for misplaced standard attributes on enum declarations. Each case expects deletion of leading `[[nodiscard]]` and reinsertion at the correct grammar position, including spelled variants with comments and qualified names like `NS::E5`. Study note: this is a precise source-range movement test for attribute parsing/recovery.
