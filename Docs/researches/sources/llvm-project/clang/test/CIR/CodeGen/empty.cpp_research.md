# Research: sources/llvm-project/clang/test/CIR/CodeGen/empty.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/empty.cpp`
Ensures a declaration-only C++20 TU (concepts, templates, alias, using-shadow, deduction guide, static_assert) produces no emitted code. Its role is purely negative coverage: accidental eager emission is the failure mode.
