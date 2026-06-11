# Research: sources/llvm-project/llvm/lib/CodeGen/RemoveRedundantDebugValues.cpp

Source group: `group-006302-8067bb8e4224`
Grouped report: `Docs/researches/groups/group-006302-8067bb8e4224_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RemoveRedundantDebugValues.cpp`
- Purpose: removes redundant post-regalloc `DBG_VALUE` machine instructions within a basic block using two local scans with different redundancy notions.
- Important symbols: `reduceDbgValsBackwardScan` removes earlier duplicates inside consecutive DBG_VALUE runs; `reduceDbgValsForwardScan` removes later duplicates until the tracked location register is clobbered; stats are split into `NumRemovedBackward` and `NumRemovedForward`.
- Dependencies: works on `MachineFunction`/`MachineBasicBlock`, consults `TargetRegisterInfo` for clobber detection, and keys tracked values by `DebugVariable` plus expression/inlined-at context.
- Integration role: legacy and new PM pass wrappers skip functions without debug info or with `DICompileUnit::NoDebug`; CFG is preserved.
- Risks: intentionally limited to `DBG_VALUE`; `DBG_VALUE_LIST` causes tracking to be dropped rather than modeled, non-register locations are conservatively untracked, and the forward scan mutates the `DenseMap` while iterating, so this logic is delicate to maintain.
- Study notes: read the file as two complementary cleanups: backward scan compresses adjacent debug streams, forward scan removes re-statements of the same variable location across ordinary code until clobber.
