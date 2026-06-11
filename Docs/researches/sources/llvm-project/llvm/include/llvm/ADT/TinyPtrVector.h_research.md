# Research: sources/llvm-project/llvm/include/llvm/ADT/TinyPtrVector.h

Source group: `group-006155-134b27f98158`
Grouped report: `Docs/researches/groups/group-006155-134b27f98158_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/TinyPtrVector.h`
- Purpose: pointer-only container optimized for the common cases of zero or one element, with fallback to heap-allocated `SmallVector` for larger counts.
- Important symbols: storage is `PointerUnion<EltTy, SmallVector<EltTy,4>*>`; iterators are raw `EltTy*`; copy/move constructors and assignment preserve the small/single/vector encodings.
- Dependencies/integration: uses `PointerUnion`, `ArrayRef`, and `SmallVector`.
- Risks: cannot store null pointers by design; `pop_back()` on vector form does not collapse back to single-pointer form, so representation may remain heap-backed after shrinking; begin/end for singleton state depend on `EltTy` being the first `PointerUnion` alternative.
- Study notes: understand the three states: null/single/vector. Many methods deliberately favor simple transitions over aggressive re-compaction.
