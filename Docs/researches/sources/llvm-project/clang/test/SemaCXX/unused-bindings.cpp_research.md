# Research: sources/llvm-project/clang/test/SemaCXX/unused-bindings.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/unused-bindings.cpp`
- Purpose: tests `-Wunused` on structured bindings in C++26, especially underscore names and per-binding `[[maybe_unused]]`.
- Important symbols/config: `auto &[_, _]`, mixed used/unused binding names, and attribute placement on individual bindings.
- Dependencies/integration: structured binding decomposition plus new C++26 unused-variable policy.
- Risks/study notes: underscores are not automatically exempt; the diagnostic is on the synthesized binding aggregate spelling (`'[a1, _]'`).
