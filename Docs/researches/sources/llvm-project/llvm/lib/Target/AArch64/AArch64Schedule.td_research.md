# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64Schedule.td

Source group: `group-006419-4ac220bb51f1`
Grouped report: `Docs/researches/groups/group-006419-4ac220bb51f1_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64Schedule.td`
- Purpose: declares the generic AArch64 scheduling vocabulary used by all subtarget schedule models.
- Important symbols/config:
  - `PredicateProlog` injects `AArch64InstrInfo *TII` into scheduling predicate evaluation contexts.
  - Defines the core `SchedWrite`/`SchedRead` classes: integer (`WriteI`, `WriteISReg`, `ReadIM`, etc.), control-flow (`WriteBr`, `WriteBrReg`), memory (`WriteLD`, `WriteST`, `WriteLDIdx`, `ReadAdrBase`), FP (`WriteF`, `WriteFDiv`, `WriteFMul`), SIMD (`WriteVd`, `WriteVq`, `WriteVLD`, `WriteVST`), atomics (`WriteAtomic`), and SIMD MAC forwarding reads (`ReadVMAC`, `ReadVMACAccum`).
  - Encodes a few composed sequences: `WriteLDAdr`, `WriteAdrAdr`, `WriteSTX`, `WriteVLDShuffle`, `WriteVLDPairShuffle`, `WriteVSTShuffle`, `WriteVSTPairShuffle`.
- Dependencies/integration:
  - This is the shared contract consumed by subtarget-specific `.td` files such as TSV110/ThunderX/ThunderX2/ThunderX3.
  - TableGen-generated scheduler tables rely on these symbolic names to connect generic instruction classes with machine-specific `WriteRes`/`InstRW`.
- Risks:
  - The file is intentionally abstract; any new opcode family or microarchitectural distinction that lacks a corresponding generic class must be approximated or overloaded in subtarget models.
  - Composed `WriteSequence` classes can hide multi-step semantics if a reader only checks concrete subtarget files.
- Study notes:
  - Read this first when studying any AArch64 scheduling model; it defines the canonical namespace every subtarget specializes.
  - The comments are short but important because many downstream files only reference these names.
