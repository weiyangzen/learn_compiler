# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineInstrBuilder.h

Source group: `group-006175-d344c939420e`
Grouped report: `Docs/researches/groups/group-006175-d344c939420e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineInstrBuilder.h`
- Purpose: provides fluent helpers for constructing and inserting `MachineInstr`s, plus small metadata-preservation and bundling helpers.
- Important symbols: `RegState` bitmask enum and helpers (`getDefRegState`, `hasRegState`, `getRegState`); `MIMetadata` for propagating `DebugLoc`, `PCSections`, MMRA, and deactivation symbol; `MachineInstrBuilder` fluent API with `addReg`, `addDef`, `addUse`, `addImm`, `addFrameIndex`, `addMemOperand`, `setMIFlags`, `copyImplicitOps`, etc.; overloaded `BuildMI` entry points; debug-value-specific `BuildMI` overloads; spill-debug helpers; `MIBundleBuilder`.
- Dependencies/integration: layered directly on `MachineFunction`, `MachineBasicBlock`, `MachineInstr`, `MachineOperand`, target register info, GlobalISel utils, and IR metadata.
- Risks: `RegState::_Reserved` exists specifically to catch accidental `true`/`false` misuse; builder correctness still depends on the caller choosing the right insertion point, destination defs, and metadata propagation. Bundle-aware overloads matter when inserting inside bundles.
- Study notes: this is convenience infrastructure, but it encodes LLVM MIR construction idioms. `MIMetadata` is particularly important for preserving non-obvious metadata across instruction rewrites.
