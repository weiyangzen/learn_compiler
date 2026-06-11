# Research: sources/llvm-project/clang/test/Driver/msvc-static-rtti.cpp

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/msvc-static-rtti.cpp`
- Purpose: checks static RTTI library macro handling on MSVC when RTTI is disabled.
- Important configuration: `-fno-rtti` implies `-D_HAS_STATIC_RTTI=0`; `-frtti` should not.
- Dependencies/integration: compile-command macro injection only.
- Risks/study notes: minimal but ABI/library-compat relevant.
