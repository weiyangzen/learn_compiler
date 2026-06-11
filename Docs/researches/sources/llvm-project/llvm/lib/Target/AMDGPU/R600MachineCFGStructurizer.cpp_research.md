# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600MachineCFGStructurizer.cpp

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600MachineCFGStructurizer.cpp`
Purpose: late `MachineFunctionPass` that rewrites reducible R600 machine CFGs into explicit `IF`/`ELSE`/`ENDIF`, `WHILELOOP`/`ENDLOOP`, `BREAK`, and `CONTINUE` instruction sequences for the final VLIW control-flow form. Important symbols: `R600MachineCFGStructurizer`, `BlockInformation`, SCC/block ordering via `orderBlocks`, pattern reducers `serialPatternMatch` / `ifPatternMatch` / `loopendPatternMatch`, and helpers like `reversePredicateSetter`, `cloneBlockForPredecessor`, `mergeIfthenelseBlock`, `mergeLoopbreakBlock`; it depends on `MachineLoopInfo`, dominator/postdominator trees, `R600InstrInfo`, and `R600RegisterInfo`. Integration/risk: `R600TargetMachine` runs it in `addPreEmitPass`; the file explicitly marks machine verification as failing, hard-fails on irreducible CFGs and several unimplemented “extra register needed” cases, assumes no jump tables, and mutates CFG plus instructions aggressively, so study it as a fragile legacy structurizer with several known escape hatches.
