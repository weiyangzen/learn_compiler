# Research: sources/llvm-project/llvm/include/llvm/CodeGenTypes/LowLevelType.h

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGenTypes/LowLevelType.h`
Purpose: defines `LLT`, the low-level type abstraction used by GlobalISel/MachineInstr-level instruction selection. Important symbols/configuration: `LLT::Kind` distinguishes scalar/integer/float/pointer and vectorized variants; builders like `scalar`, `integer`, `floatingPoint`, `pointer`, `vector`, `fixed_vector`, `scalable_vector`; rich predicates and transforms; compact 64-bit packing layout with explicit bitfield metadata; `DenseMapInfo<LLT>`; and the global `ExtendedLLT` switch controlling whether kind/FP semantics are preserved versus collapsing to scalar bags-of-bits. Dependencies include `APFloat`, `MVT`, `ElementCount`, and debug/error utilities. Integration role: core GlobalISel type currency, more machine-oriented than `EVT` and richer than raw size/address-space tuples. Risks/study notes: the `ExtendedLLT` mode materially changes equality/representation semantics, so any consumer assuming float-vs-integer distinction must account for it; scalable vectors and pointer vectors also have separate packed layouts worth understanding when debugging type corruption.
