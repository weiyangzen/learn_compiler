# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMInstructionSelector.cpp

Source group: `group-006481-b86f04d057a8`
Grouped report: `Docs/researches/groups/group-006481-b86f04d057a8_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstructionSelector.cpp`

Purpose: hand-written GlobalISel selector for ARM generic machine IR not covered by generated match tables. It converts generic ops into ARM/Thumb instructions, especially for integer extensions, compares, selects, globals, loads/stores, pointer ops, and basic VFP cases.

- Important symbols/configuration: `ARMInstructionSelector`; `OpcodeCache` caches ARM-vs-Thumb opcode choices; `guessRegClass`, `selectCopy`, `selectMergeValues`, `selectUnmergeValues`; compare helpers `CmpConstants`, `InsertInfo`, `selectCmp`, `insertComparison`; global-address lowering in `selectGlobal`; VFP immediate renderers `renderVFPF32Imm`/`renderVFPF64Imm`; fallback `select()` switch over generic opcodes.
- Dependencies: generated matcher fragments from `ARMGenGlobalISel.inc`; `ARMRegisterBankInfo`, `ARMSubtarget`, `ARMBaseInstrInfo`, `MachineRegisterInfo`, `MachineConstantPool`; ARM helpers like `predOps`, `condCodeOp`, `ARM_AM::ShiftOpc`. It assumes register-bank assignments from earlier GISel phases.
- Integration role: sits after legalization/bank selection and before register allocation, bridging generic ops to real ARM machine instructions. It explicitly cooperates with VFP defs from `ARMInstrVFP.td` via opcodes like `VCMPS`, `VCMPD`, `VLDRS/D`, `VSTRS/D`, `VMOVDRR`, `VMOVRRD`.
- Risks: many paths are intentionally narrow. `G_SELECT` only supports 32-bit GPR data with 1-bit GPR condition. `G_FCONSTANT` always lowers via constant pool here, even though TableGen supports encodable VFP immediates. Several cases hardcode assumptions like 32-bit pointers, `R9` as SB for RWPI, non-Thumb support for shifts/constants, and no TLS support.
- Study notes: start with `OpcodeCache` to understand mode-dependent opcode choice, then read `selectCmp` and `selectGlobal` because they contain the most nontrivial multi-instruction lowering. The generated `selectImpl()` handles easy cases first; this file is mostly the custom tail.
