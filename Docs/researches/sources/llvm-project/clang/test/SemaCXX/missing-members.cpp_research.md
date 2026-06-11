# Research: sources/llvm-project/clang/test/SemaCXX/missing-members.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/missing-members.cpp`
- `Purpose / integration`: Negative lookup test for missing namespace/class/struct/union members, including nested qualification and inheritance-qualification cases.
- `Key points`: It checks missing namespace members, invalid out-of-line definitions for nonexistent members, invalid `using` declarations, and qualified member calls like `ptr->S1::run()` where the named base lacks the member. Useful as a baseline for “no member named” diagnostics.
