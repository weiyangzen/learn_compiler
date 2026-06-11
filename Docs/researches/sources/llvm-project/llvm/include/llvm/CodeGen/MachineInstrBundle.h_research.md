# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineInstrBundle.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineInstrBundle.h`
- Purpose: declares bundle-finalization utilities plus operand/register analysis helpers for machine-instruction bundles, where a synthetic `BUNDLE` MI summarizes a tightly coupled instruction group.
- Important symbols: `finalizeBundle`/`finalizeBundles` create the `BUNDLE`, mark internal reads, and copy externally visible defs/uses; `getBundleStart`/`getBundleEnd` walk `isBundledWithPred/Succ`; `MIBundleOperandIteratorBase` and `mi_bundle_ops` flatten operands across a bundle; `VirtRegInfo`/`PhysRegInfo` and `Analyze*InBundle` expose per-register bundle-level effects.
- Dependencies: relies on `MachineBasicBlock`, `MachineInstr`, `MachineOperand`, pass-manager mixins, and register-analysis types like `LaneBitmask`, `MachineRegisterInfo`, `TargetRegisterInfo`.
- Integration role: foundational for any pass that must treat a bundle as one scheduling or semantic unit while still inspecting member instructions and operands.
- Risks: bundle correctness depends on `InsideBundle` flags and internal-read marking staying consistent; the `end()` helpers use `instr_begin()->operands_end()` via `const_cast`, which assumes the block has a usable instruction list/sentinel context; analysis comments explicitly require “fresh iterator” usage.
- Study notes: pair this with `MachineRegisterInfo` bundle iterators and `MachineInstrBundleIterator.h`; understand the distinction between bundle-internal dataflow and externally visible defs/uses.
