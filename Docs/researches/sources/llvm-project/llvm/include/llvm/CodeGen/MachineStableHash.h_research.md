# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineStableHash.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineStableHash.h`
- Purpose: stable hashing utilities for MIR entities across runs/modules.
- Important symbols: `stableHashValue` overloads for `MachineOperand`, `MachineInstr`, `MachineBasicBlock`, `MachineFunction`; `MachineInstr` hashing has knobs for vregs, constant-pool indices, and memoperands.
- Dependencies: `StableHashing.h` and core machine IR classes.
- Integration role: supports reproducible identification/fingerprinting of MIR for tooling, caching, or diagnostics.
- Risks: caller-chosen flags materially change hash semantics; omitting vregs/memoperands can intentionally collapse distinctions.
- Study notes: treat these APIs as “choose your stability granularity” rather than one canonical MIR hash.
