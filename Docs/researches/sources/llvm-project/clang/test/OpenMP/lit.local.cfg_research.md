# Research: sources/llvm-project/clang/test/OpenMP/lit.local.cfg

Source group: `group-005877-778558911cdd`
Grouped report: `Docs/researches/groups/group-005877-778558911cdd_research.md`

## `sources/llvm-project/clang/test/OpenMP/lit.local.cfg`
- Purpose: local lit configuration for the OpenMP test directory.
- Important symbols/config: inserts a `FileCheck --allow-unused-prefixes` substitution via `ToolSubst`, and marks z/OS targets unsupported with a regex on `config.target_triple`.
- Integration/risk/study notes: this affects all sibling tests by relaxing FileCheck prefix strictness and filtering unsupported platforms; changing it can alter many test outcomes at once.
