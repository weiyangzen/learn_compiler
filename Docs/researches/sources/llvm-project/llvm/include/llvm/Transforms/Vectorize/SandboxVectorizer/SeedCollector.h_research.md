# Research: sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/SeedCollector.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Vectorize/SandboxVectorizer/SeedCollector.h`
- Purpose: collects and groups candidate load/store “seed” instructions for sandbox vectorization.
- Important symbols: `SeedBundle`, `MemSeedBundle`, `StoreSeedBundle`, `LoadSeedBundle`, `SeedContainer`, `SeedCollector`, `getSlice`, `erase`.
- Dependencies/config: uses `ScalarEvolution`, SandboxIR `Utils`, bit tracking via `BitVector`, and `Context` erase callbacks.
- Integration role: front-end discovery layer feeding `SeedCollection` and bottom-up vectorization with ordered, sliceable candidate bundles.
- Risks: “erase” is mostly logical (mark used) rather than structural, so clients must respect used-lane state. Bundle grouping by `(pointer, type, opcode)` plus size limiting trades quality for compile-time and may miss profitable cross-group combinations.
- Study notes: `AllowDiffTypes` alters keying behavior, and `getSlice` explicitly caps total bit width and can enforce power-of-2 widths.
