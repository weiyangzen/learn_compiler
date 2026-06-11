# Research: sources/llvm-project/clang/test/Parser/extern-template-attributes.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/extern-template-attributes.cpp`
- Purpose: validates that attributes cannot appear before `extern template` explicit instantiations.
- Key details: tests C++11 attributes, GNU attributes, and `__declspec`; the first two say attributes cannot appear here, while `__declspec` fails earlier as an unexpected unqualified-id.
- Integration/risk/study notes: narrow declaration-placement rule test.
