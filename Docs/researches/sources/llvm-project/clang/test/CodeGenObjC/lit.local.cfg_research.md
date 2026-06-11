# Research: sources/llvm-project/clang/test/CodeGenObjC/lit.local.cfg

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenObjC/lit.local.cfg`
- Purpose: marks ObjC codegen tests unsupported on AIX and z/OS.
- Key items: `config.target_triple` filter.
- Role/risk/study: platform gating only.
