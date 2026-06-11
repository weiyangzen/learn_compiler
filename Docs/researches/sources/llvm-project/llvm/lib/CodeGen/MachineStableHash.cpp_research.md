# Research: sources/llvm-project/llvm/lib/CodeGen/MachineStableHash.cpp

Source group: `group-006295-18af291c5a5d`
Grouped report: `Docs/researches/groups/group-006295-18af291c5a5d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineStableHash.cpp`
- Purpose: computes stable hashes for `MachineOperand`, `MachineInstr`, `MachineBasicBlock`, and `MachineFunction`, intended to be reproducible across runs/modules and useful for CSE-like matching.
- Important symbols: overloaded `stableHashValue(...)` functions. Operand hashing is type-specific; instruction hashing includes opcode, flags, operands, and optionally memoperands; block/function hashing combines child hashes. Several `STATISTIC`s count bailout cases when unsupported/non-stable operand forms appear.
- Dependencies: uses LLVM stable-hash utilities, structural hashing for globals, MIR classes, `MachineRegisterInfo`, `MachineMemOperand`, and target register info for regmask sizing.
- Integration role: offers a deterministic MIR fingerprinting primitive. Notably, virtual register operands are hashed by defining opcode set rather than raw vreg number, and instruction hashing can omit vreg defs (`HashVRegs=false`) to support equivalence testing that ignores SSA naming.
- Risks: many operand kinds intentionally return `0` and increment bailout counters (`MachineBasicBlock`, constant-pool index in operand hashing path, unnamed target indices, unsupported metadata, some globals/block addresses). A `0` return means “no stable hash could be computed”, so users must treat it as failure, not a valid digest. Memoperand fields are truncated to `unsigned`.
- Study notes: pay attention to the special-case CPI handling in instruction hashing: CPI operands can still be hashed directly even though generic operand hashing bails out on `MO_ConstantPoolIndex`. Also note that block/function hashes are shallow structural combinations and explicitly omit many properties per TODO comments.
