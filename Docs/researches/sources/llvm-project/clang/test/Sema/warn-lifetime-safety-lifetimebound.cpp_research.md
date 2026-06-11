# Research: sources/llvm-project/clang/test/Sema/warn-lifetime-safety-lifetimebound.cpp

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-lifetimebound.cpp`
- Purpose: validates `-Wlifetime-safety-lifetimebound-violation`, specifically whether implementations actually preserve lifetimes promised by `[[clang::lifetimebound]]`.
- Important symbols/config: `MyObj` owner, `View` pointer-like wrapper, helper functions `not_lb`, `lb`, `not_lb_view`, `lb_view`; tests free functions, aliases, nested passthroughs, unnamed parameters, redeclarations, implicit `this`, and assignment operators.
- Dependencies/integration: semantic contract checker for lifetimebound rather than dangling-use detection.
- Risks/study notes: warning text is about unverifiable lifetime binding, not immediate dangling; useful to distinguish missing/incorrect annotation propagation from downstream lifetime bugs.
