# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64RegisterBanks.td

Source group: `group-006407-b136207115c3`
Grouped report: `Docs/researches/groups/group-006407-b136207115c3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64RegisterBanks.td`
- Purpose: Defines GlobalISel register banks for AArch64.
- Important symbols: `GPRRegBank`, `FPRRegBank`, `CCRegBank`.
- Dependencies: Uses register classes declared elsewhere: `XSeqPairsClass`, `QQQQ`, `ZPR`, `CCR`.
- Integration role: Provides the coarse bank partitioning used by GlobalISel/legalization: general-purpose, floating/vector/scalable-vector, and condition-code state.
- Risks: Minimal in this file, but bank membership affects instruction selection and cross-bank copies broadly.
- Study notes: Notably, scalable vector `ZPR` shares the `FPR` bank, and NZCV lives alone in `CC`.
