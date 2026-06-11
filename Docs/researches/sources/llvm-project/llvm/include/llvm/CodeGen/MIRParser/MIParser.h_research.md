# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MIRParser/MIParser.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MIRParser/MIParser.h`
- Purpose: declaration surface for the MIR machine-instruction parser, including per-target symbol tables and per-function parsing state.
- Important symbols: `VRegInfo` kind/class/bank metadata; `PerTargetMIParsingState` name-to-opcode/register/mask/subreg/flag/class/bank maps; `PerFunctionMIParsingState` slot maps, MBB/vreg/frame-index/metadata tracking; top-level parse helpers for MBB defs, instructions, registers, stack objects, MDNodes, etc.
- Dependencies/integration: depends on MIR YAML/text syntax, `MachineFunction`, `TargetSubtargetInfo`, register banks/classes, metadata tracking, and source diagnostics.
- Risks/study notes: parsing is intentionally two-pass so MBB references resolve after definitions; unions in `VRegInfo` make kind correctness important; many parser helpers expose ABI-relevant textual names for registers, masks, target flags, and stack objects.
