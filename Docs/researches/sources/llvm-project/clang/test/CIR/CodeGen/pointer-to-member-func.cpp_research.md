# Research: sources/llvm-project/clang/test/CIR/CodeGen/pointer-to-member-func.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/pointer-to-member-func.cpp`
Purpose: covers PMF constants, null/virtual/non-virtual representations, returning PMFs, and invoking them through `(obj->*func)(arg)`. Important symbols are global PMFs `m1_ptr`/`m2_ptr`/`pmf1`, constant helper globals used after lowering, and the call path that computes adjusted `this`, detects virtual vs non-virtual dispatch, and selects the callee. Integration role: this is the main functional/ABI test for PMF lowering and call generation, with explicit x86/AArch64 splits. Risks/study notes: current comments note calling-convention-lowering gaps; the largest fragility is the virtual-call path, especially target-specific tag-bit interpretation and vtable-slot address calculation.
