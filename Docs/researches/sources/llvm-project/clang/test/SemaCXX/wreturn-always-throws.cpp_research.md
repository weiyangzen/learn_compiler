# Research: sources/llvm-project/clang/test/SemaCXX/wreturn-always-throws.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/wreturn-always-throws.cpp`
False-positive prevention for return analysis when control flow ends in an always-throwing helper, including template helpers and member specializations. There are no expected diagnostics; the purpose is to keep `-Wreturn-type` and `-Winvalid-noreturn` quiet in these cases.
