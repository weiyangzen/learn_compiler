# Research: sources/llvm-project/lld/COFF/ICF.cpp

## Purpose
`ICF.cpp` implements COFF Identical Code Folding, a size optimization that finds equivalent live COMDAT sections and replaces duplicates with a selected representative. COFF enables ICF by default, with compatibility constraints modeled after MSVC behavior.

## Important APIs and Data Structures
The file exposes `doICF(COFFLinkerContext &ctx)`. The internal `ICF` class owns a vector of candidate `SectionChunk *`, an iteration counter `cnt`, an atomic `repeat` flag, and the linker context. Important methods are `isEligible`, `equalsConstant`, `equalsVariable`, `assocEquals`, `segregate`, `forEachClass`, and `run`. It relies on per-section `eqClass[2]` values to refine equivalence classes.

## Control Flow
`run` collects eligible live, read-only COMDAT `SectionChunk`s from `ctx.driver.getChunks()` and assigns unique classes to ineligible or merge-chunk sections. It initializes candidate classes with xxhash hashes of section contents, mixes referenced-symbol class hashes, sorts by class, partitions by constant properties, then repeatedly partitions by relocation-target classes until stable. Final class ranges with more than one member are folded by calling `replace` on the representative chunk.

## Dependencies
The implementation depends on `Chunks`, `Symbols`, `COFFLinkerContext`, LLD timers, LLVM parallel algorithms, time profiling, stable sorting, atomics, and `xxhash`. It reads configuration such as `ctx.config.doICF`, machine type, merge chunks, `SectionChunk::keepUnique`, and chunk liveness.

## Integration Points
ICF runs after input sections and symbols have enough metadata for liveness, COMDAT status, relocations, associative children, and address-significance decisions. It mutates `SectionChunk` replacement state, which later writer, map, and debug paths observe when laying out the output. It also respects string tail merging by forcing merge-owned sections into unique classes.

## Risks
Eligibility is intentionally conservative for data: folding arbitrary read-only data can break programs that depend on address identity. Associative metadata filtering must stay synchronized with debug and guard metadata section names. Parallel class partitioning depends on non-overlapping ranges and stable class boundaries; mistakes can cause nondeterminism or data races. ARM64EC entry thunk equivalence is part of variable comparison and can affect hybrid images.

## Test and Build Signals
Good tests include `/opt:icf` folding and non-folding cases, vtables, `.pdata`/`.xdata`, address-significance tables, associative COMDATs, string tail merging interaction, and guard metadata. Build signals are mostly type/API changes in `SectionChunk`, `DefinedRegular`, or LLVM parallel utilities.

