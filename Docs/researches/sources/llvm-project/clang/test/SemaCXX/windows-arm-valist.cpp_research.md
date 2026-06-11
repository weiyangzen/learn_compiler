# Research: sources/llvm-project/clang/test/SemaCXX/windows-arm-valist.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/windows-arm-valist.cpp`
ABI sanity test for Windows ARM: `va_list` should be `char *`. The whole file is a compile-time `static_assert` built from a tiny `is_same` template.
