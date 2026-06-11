# Research: sources/llvm-project/clang/test/SemaCXX/ms-implicit-complete-dtor.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-implicit-complete-dtor.cpp`
- `Purpose / integration`: MSVC ABI regression for implicit complete-destructor emission and the resulting diagnostics when virtual-base destruction is deleted/inaccessible.
- `Key points`: `t1`, `t2`, and `t3` show deleted or private destructors in fields / virtual bases being diagnosed when `delete p` first requires the implicit complete destructor. This is ABI-driven semantic timing, not just normal destructor synthesis.
