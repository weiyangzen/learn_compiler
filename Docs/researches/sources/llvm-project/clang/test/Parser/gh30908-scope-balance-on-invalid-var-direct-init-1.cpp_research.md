# Research: sources/llvm-project/clang/test/Parser/gh30908-scope-balance-on-invalid-var-direct-init-1.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/gh30908-scope-balance-on-invalid-var-direct-init-1.cpp`
- Purpose: regression for scope balance after invalid direct initialization involving namespaces and static member definitions.
- Key details: failed use of `Hexagon::NoRegister` inside a function and again in `HexagonMCChecker::Unconditional` should not corrupt later parsing; file is run with low error limit.
- Integration/risk/study notes: scope-stack integrity under early semantic errors is the main concern.
