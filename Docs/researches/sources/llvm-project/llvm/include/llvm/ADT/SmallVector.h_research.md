# Research: sources/llvm-project/llvm/include/llvm/ADT/SmallVector.h

Source group: `group-006155-134b27f98158`
Grouped report: `Docs/researches/groups/group-006155-134b27f98158_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/SmallVector.h`
- Purpose: LLVM’s inline-storage vector; keeps up to `N` elements in-object, then grows to heap storage. The file layers storage/control (`SmallVectorBase`), element-type policy (`SmallVectorTemplateBase`), generic operations (`SmallVectorImpl`), and public container (`SmallVector<T, N>`).
- Important symbols: `SmallVectorBase<Size_T>` owns `BeginX/Size/Capacity` and out-of-line growth hooks; `SmallVectorTemplateCommon<T>` provides iterator/data access plus reference-invalidation checks; `SmallVectorTemplateBase<T, trivially-copyable>` splits non-trivial vs POD-like element handling; `CalculateSmallVectorDefaultInlinedElements<T>` chooses default `N` to target ~64-byte objects.
- Dependencies/integration: relies on `ArrayRef`, `iterator_range`, ADL helpers, `DenseMapInfo`, and low-level `malloc/free`; helper APIs `to_vector`/`to_vector_of` turn ranges into `SmallVector`. `DenseMapInfo<SmallVector<T,N>>` makes vectors usable as dense-map keys if `T` is hashable.
- Risks: explicitly not exception-safe; many operations assume internal references are handled correctly and use assertions to catch invalidation bugs; `resetToSmall()` sets capacity to `0` with a `FIXME`; move/copy paths depend on triviality traits and raw `memcpy`/manual destruction.
- Study notes: track the two storage modes (`isSmall()` vs heap) and the growth flow `mallocForGrow -> moveElementsForGrow -> takeAllocationForGrow`; most mutating APIs in `SmallVectorImpl` are standard-vector-like but tuned around aliasing and inline storage.
