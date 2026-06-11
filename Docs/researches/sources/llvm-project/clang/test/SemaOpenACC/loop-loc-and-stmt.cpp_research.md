# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-loc-and-stmt.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-loc-and-stmt.cpp`
C++ analogue of the loop placement test, extended with member functions, templates, and range-based `for`. It confirms `loop` still cannot prefix declarations, `while`, `do`, or compound statements, but may decorate ordinary and range-based `for` loops in member and template contexts. Risk here is mostly parser drift between C and C++ statement grammars.
