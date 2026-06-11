# Research: sources/llvm-project/clang/test/CIR/CodeGen/builtin-verbose-trap.cpp

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/builtin-verbose-trap.cpp`
- Purpose: ensures `__builtin_verbose_trap` lowers to plain trap operations, ignoring message strings in observable IR here.
- Important symbols/config: `test_basic`, `test_multiple(bool)`; CIR expects `cir.trap`, LLVM/OGCG expect `llvm.trap`.
- Dependencies/integration: minimal builtin lowering coverage with C++20 enabled.
- Risks/study notes: the key invariant is that multiple source trap sites remain distinct trap ops/calls; no visible metadata for category/reason is asserted in this file.
