# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineOperand.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineOperand.h`
- Purpose: defines the packed, trivially destructible tagged union for every machine-instruction operand kind.
- Important symbols: `MachineOperandType` spans registers, immediates, basic blocks, frame indices, constant/jump-table/target indices, globals, symbols, regmasks, metadata, CFI, intrinsic/predicate/shuffle/lane-mask, and debug instruction references; compact bitfields encode register semantics like def/use, implicit, dead/kill, renamable, undef, internal-read, early-clobber, debug, and ties; factory methods `Create*` and mutation methods `ChangeTo*` cover all kinds.
- Dependencies: `Register`, `Intrinsic`, `LaneBitmask`, target register info, metadata/symbol types, and `MachineInstr`/`MachineRegisterInfo` friendship for use-def list maintenance.
- Integration role: this is the core ABI of MIR instructions; almost every codegen analysis or transform consumes these flags and payloads.
- Risks: many queries/mutators assert on operand kind, so misuse is fail-fast only in asserts; bitfield widths constrain target flags/subregs/tie encoding; parent pointers are copied by the copy ctor pattern and must be cleared if operands escape an instruction; `readsReg()` deliberately excludes `undef` and `internal-read`, which matters in bundle analysis.
- Study notes: memorize the register flag semantics and the distinction between `isKill/isDead`, `isUndef`, and `isInternalRead`; pair with `MachineRegisterInfo` to understand use-def chains.
