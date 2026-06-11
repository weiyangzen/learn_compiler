# Research: sources/llvm-project/clang/test/CIR/CodeGen/call.c

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/call.c`
- Purpose: C call-lowering coverage for aggregate by-value params/returns, temporary aggregate calls, pure/const call attributes, and atomic function pointer calls.
- Important symbols/config: `f2/f4/f7/f8/f9/f12/f13`; structs `S`, `Big`; attributes `pure` and `const`; `_Atomic(void(*)(void)) fp`.
- Dependencies/integration: compares CIR abstract aggregate calls with LLVM ABI lowering differences, especially OGCG byval/sret behavior for large structs. Also maps CIR `side_effect(pure|const)` to LLVM memory effects attributes.
- Risks/study notes: best single file for studying call ABI divergence between CIR->LLVM and legacy codegen. `f13` is a focused atomic-load-then-call test.
