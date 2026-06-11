# Research: sources/llvm-project/llvm/lib/DWARFLinker/Parallel/SyntheticTypeNameBuilder.h

Source group: `group-006320-f05a437e33eb`
Grouped report: `Docs/researches/groups/group-006320-f05a437e33eb_research.md`

## `sources/llvm-project/llvm/lib/DWARFLinker/Parallel/SyntheticTypeNameBuilder.h`
Declares the synthetic-type-name builder and ordered-child index helper. Important symbols are `SyntheticTypeNameBuilder::assignName`, the internal `add*` helpers, the `SyntheticName` buffer, recursion counter, and `OrderedChildrenIndexAssigner`’s fixed-size index buckets. Dependencies are `DWARFLinkerCompileUnit.h`, `DWARFLinkerGlobalData.h`, and LLVM `SmallString`/`SmallVector`. Integration role: this is the public interface for creating deduplication keys before type-pool insertion; risks are header/implementation drift, notably the declared but differently-shaped `addOrderedName(CompileUnit&, ...)` helper versus the actual used overload. Study notes: the comments describe naming examples and are useful for decoding the prefix scheme in the `.cpp`.
