# Research: sources/llvm-project/clang/test/SemaCXX/microsoft-super.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/microsoft-super.cpp`
- `Purpose / integration`: Covers `__super` member lookup under MS extensions, including access-control propagation through inheritance.
- `Key points`: `test0` uses `__super::foo` for overload resolution; `test1` shows private inheritance blocks `C` from using `A::foo` via `__super`; `test2` shows acceptable public/private mix through intermediate bases. Study note: `__super` behaves like a special base qualifier, not a bypass of access rules.
