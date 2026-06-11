# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64MIPeepholeOpt.cpp

Source group: `group-006405-e3eedcee3c52`
Grouped report: `Docs/researches/groups/group-006405-e3eedcee3c52_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64MIPeepholeOpt.cpp`
- Purpose: SSA-form MIR peephole pass that replaces multi-instruction patterns with cheaper or more canonical AArch64 sequences, especially around immediates, redundant zero-extends, lane inserts, identical-input selects, and 32-bit aliases.
- Important symbols/config: `AArch64MIPeepholeOptImpl` owns the logic. Reusable machinery is centered on templated `splitTwoPartImm`, with pluggable split/build callbacks. Key transforms are implemented in `visitORR`, `visitINSERT`, `visitADDSUB`, `visitADDSSUBS`, `visitINSviGPR`, `visitINSvi64lane`, `visitFMOVDr`, `visitUBFMXri`, and `visitCopy`.
- Dependencies: uses `AArch64ExpandImm`, `AArch64AddressingModes`, `MachineLoopInfo`, `MachineRegisterInfo`, `AArch64InstrInfo`, and register-class queries. The loop-invariance check in `checkMovImmInstr` avoids pessimizing loop bodies.
- Integration role: local MIR simplifier that preserves CFG and assumes SSA. It fires before lowering away virtual-register structure, making use-def chains and register classes central to its reasoning.
- Risks: many transforms rely on `getUniqueVRegDef`, one-use properties, and exact opcode forms; they will silently bail in less-structured MIR. Some rewrites materialize explicit instructions to preserve zeroing semantics (`FMOVSWr`, `FMOVXDr`) or NZCV behavior, so flag/liveness correctness is subtle. The pass assumes real AArch64 semantics only for non-generic opcodes.
- Study notes: the immediate-splitting framework is the core abstraction. Read `checkMovImmInstr` and `splitTwoPartImm` first, then the per-op visitors. The pass comment block is unusually complete and maps directly to the implemented cases.
