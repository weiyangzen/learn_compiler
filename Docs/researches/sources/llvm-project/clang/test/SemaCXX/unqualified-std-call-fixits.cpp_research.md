# Research: sources/llvm-project/clang/test/SemaCXX/unqualified-std-call-fixits.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/unqualified-std-call-fixits.cpp`
- Purpose: fix-it test for warning on unqualified `std::move` / `std::forward` calls.
- Important symbols/config: runs a `-fixit` roundtrip; declares toy `std::move` / `std::forward`, imports `using namespace std`, and checks rewritten source with `FileCheck`.
- Dependencies/integration: semantic warning plus source-edit production.
- Risks/study notes: this is specifically about fix-it correctness, not just warning presence.
