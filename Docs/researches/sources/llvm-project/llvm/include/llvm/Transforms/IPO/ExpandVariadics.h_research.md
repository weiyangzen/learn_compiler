# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/ExpandVariadics.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/ExpandVariadics.h`
- Purpose: pass interface for expanding/lowering variadic functions.
- Important symbols: `ExpandVariadicsMode` with `Unspecified`, `Disable`, `Optimize`, `Lowering`; `ExpandVariadicsPass`; legacy factory `createExpandVariadicsPass`.
- Dependencies/integration: module pass straddling new PM and legacy `ModulePass *` creation; comments distinguish ABI-preserving optimization from ABI-changing lowering.
- Risks/study notes: `Lowering` explicitly changes variadic calling convention, so this pass is ABI-sensitive; constructor says command-line can override mode, so pass builders must account for global flags.
