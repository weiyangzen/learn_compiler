# Research: sources/llvm-project/llvm/lib/CodeGen/FixupStatepointCallerSaved.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/FixupStatepointCallerSaved.cpp`
- Purpose: rewrites statepoints so deopt/live GC operands in caller-saved registers are spilled to stack slots visible after the call returns, compensating for register allocator limitations.
- Important symbols/config: flags `fixup-scs-extend-slot-size`, `fixup-allow-gcptr-in-csr`, `fixup-scs-enable-copy-propagation`, `fixup-max-csr-statepoints`; main helpers are `performCopyPropagation`, `FrameIndexesCache`, `RegReloadCache`, `StatepointState`, and `StatepointProcessor`.
- Dependencies: relies on `StatepointOpers`, `StackMaps` operand encoding, `MachineFrameInfo`, target preserved-register masks via calling convention, and target spill/reload hooks.
- Integration role: machine pass over functions with GC and `STATEPOINT` pseudos; rewrites operands to `IndirectMemRefOp`, adds MMOs, inserts spills before statepoint and reloads after, including shared landing-pad reloads.
- Risks: highly ABI/GC-contract sensitive; spill-slot reuse/extension and landing-pad sharing must stay consistent; copy propagation only handles simple copy patterns and register-size matches.
- Study notes: follow the pipeline per statepoint: discover physical regs to spill, allocate/reuse FI slots, optionally rewrite spill source through a copy, rebuild the statepoint operand list, then add reloads in normal and EH paths.
