# Research: sources/llvm-project/clang/test/SemaCXX/windows-Wpadded-bitfield.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/windows-Wpadded-bitfield.cpp`
`-Wpadded` layout-diagnostic test for `ms_struct` bitfields across Windows and Linux triples. It checks anonymous zero-width bit-field alignment, same-vs-different unit sizes, large padding before larger bitfields, and tail padding. Integration role is ABI-sensitive layout diagnostics.
