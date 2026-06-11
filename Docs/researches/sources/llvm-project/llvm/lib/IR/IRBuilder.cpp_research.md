# Research: sources/llvm-project/llvm/lib/IR/IRBuilder.cpp

Source group: `group-006349-846b3683606c`
Grouped report: `Docs/researches/groups/group-006349-846b3683606c_research.md`

## `sources/llvm-project/llvm/lib/IR/IRBuilder.cpp`
- Purpose: implements many convenience builders for globals, casts, memory intrinsics, reductions, assumptions, masked/vector ops, GC statepoints, constrained FP intrinsics, and preserve-access-index intrinsics.
- Important symbols: `CreateGlobalString`, `CreateBitPreservingCastChain`, `CreateMemSet`/`CreateMemTransferInst`, `CreateMalloc`/`CreateFree`, `CreateGCStatepoint*`, `CreateConstrainedFP*`, `CreateMasked*`, `CreateVector*`, and assumption helpers using operand bundles.
- Dependencies/integration: heavily depends on `Intrinsic::getOrInsertDeclaration`, `DataLayout`, vector/scalable vector types, operand bundles, fast-math flags, and GC/statepoint intrinsics.
- Risks: many builders encode nontrivial semantic policies, e.g. pointer/address-space casts via `ptrtoint`/`inttoptr`, constrained FP attribute setup, alignment attributes on memory intrinsics, fixed-vs-scalable vector fallback behavior; misuse produces valid-looking but semantically wrong IR.
- Study notes: this file is a catalog of IR construction idioms; the highest-value pieces are the cast-chain logic, statepoint bundle assembly, constrained-FP builders, and vector/masked operation lowering choices.
