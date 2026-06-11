# Research: sources/llvm-project/clang/test/Sema/switch-default.cpp

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/switch-default.cpp`
- Purpose: checks `-Wswitch-default` in ordinary switches, enum switches, and template instantiations.
- Important symbols/configuration: `f1`, `f2`, `check_enum`, templates `t1`/`t2`, and `main` for instantiation note coverage.
- Dependencies/integration: C++11 mode only; exercises warning emission both pre- and post-template instantiation.
- Risks/study notes: records GCC-compatible behavior that enums fully covered by explicit cases still warn if no `default` exists.
