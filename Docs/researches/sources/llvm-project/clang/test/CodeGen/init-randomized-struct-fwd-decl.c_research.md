# Research: sources/llvm-project/clang/test/CodeGen/init-randomized-struct-fwd-decl.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/init-randomized-struct-fwd-decl.c`
Purpose: regression that forward declarations introduced by Clang do not prevent field-layout randomization under `-frandomize-layout-seed`. Symbols are structs `foo`, `baz`, forward-declared `bar`, `enum qux`, and functions `t1`, `t2`; checks assert field `f` is no longer at element index 0. Dependencies are randomized-struct-layout machinery and synthetic type declarations. Integration role is security-hardening correctness.
