# Research: sources/llvm-project/llvm/lib/CodeGen/FinalizeISel.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/FinalizeISel.cpp`
- Purpose: finalizes instruction selection by calling target lowering finalization, marking stack-adjusting instructions, and expanding ISel pseudos with custom inserters.
- Important symbols/config: `runImpl()` returns `{Changed, PreserveCFG}`; target hooks are `TargetLowering::finalizeLowering()` and `EmitInstrWithCustomInserter()`.
- Dependencies: `MachineFrameInfo`, `TargetInstrInfo::isFrameInstr`, `MachineInstr::isStackAligningInlineAsm`, machine/new-PM pass plumbing.
- Integration role: late ISel cleanup pass; if custom inserters create new blocks, CFG preservation is dropped in the new-PM result.
- Risks: custom inserters may replace current block and invalidate iterators, hence the local restart logic; pass assumes pseudos needing expansion are marked with `usesCustomInsertionHook()`.
- Study notes: this is a control-flow-sensitive expansion stage distinct from `ExpandPostRAPseudos`, which runs later and handles simpler post-RA pseudos.
