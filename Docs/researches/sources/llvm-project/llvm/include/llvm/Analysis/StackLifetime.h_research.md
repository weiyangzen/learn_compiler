# Research: sources/llvm-project/llvm/include/llvm/Analysis/StackLifetime.h

Source group: `group-006162-c716e6ce1ac7`
Grouped report: `Docs/researches/groups/group-006162-c716e6ce1ac7_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/StackLifetime.h`
Purpose: computes alloca live ranges using `lifetime.start`/`lifetime.end` plus block-entry boundaries as “interesting instructions.” Important symbols: `StackLifetime`, per-block `BlockLifetimeInfo` (`Begin`, `End`, `LiveIn`, `LiveOut` bitvectors), `LiveRange`, `LivenessType` (`May`/`Must`), `getLiveRange`, `isReachable`, `isAliveAfter`, and printer support including `StackLifetimePrinterPass`. Dependencies are CFG/IR classes, `BitVector`, `DenseMap`, filtered iterators, and pass-manager interfaces; the class stores numbering for allocas and interesting instructions to make overlap checks cheap. Risks/study notes: precision is intentionally limited to interesting points, so consumers must respect that abstraction; `May` vs `Must` semantics likely changes conservative behavior substantially.
