# Research: sources/llvm-project/llvm/lib/CodeGen/MIRNamerPass.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MIRNamerPass.cpp`
- Purpose: simple MIR readability pass that renames virtual registers deterministically.
- Important symbols/configuration: `MIRNamer::runOnMachineFunction`, reverse postorder traversal, `VRegRenamer`.
- Dependencies: `MIRVRegNamerUtils`, `MachineRegisterInfo`, RPO over machine CFG.
- Integration role: lighter-weight sibling of `MIRCanonicalizer`; it only renames vregs and preserves CFG.
- Risks: no scheduling/copy propagation, so output stability is limited to register naming. Behavior depends on RPO numbering of blocks.
- Study notes: this is the minimal entry point to inspect if the goal is “readable MIR names” without broader canonicalization effects.
