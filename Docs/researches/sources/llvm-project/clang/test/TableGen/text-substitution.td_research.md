# Research: sources/llvm-project/clang/test/TableGen/text-substitution.td

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/TableGen/text-substitution.td`
Purpose: checks `%sub{...}` rewriting and nested substitution index remapping in diagnostic text. `sub_test_rewrite`, `yes_no`, and `says_yes` are fed through `-gen-clang-diags-defs` with FileCheck on the rewritten format string. Integration role is correctness of backend placeholder renumbering.
