# Research: sources/llvm-project/clang-tools-extra/clangd/index/dex/Iterator.cpp

## Purpose
This file implements Dex query-tree iterators: boolean and scoring operators over sorted document IDs. These iterators are the execution engine for trigram, scope, type, proximity, and limit query composition.

## Important APIs/Data Structures
Concrete iterator classes are `AndIterator`, `OrIterator`, `TrueIterator`, `FalseIterator`, `BoostIterator`, and `LimitIterator`. `consume(Iterator&)` exhausts a tree and returns `(DocID, boost)` pairs. `Corpus` factory methods construct and optimize iterator trees through `intersect`, `unionOf`, `all`, `none`, `boost`, and `limit`.

## Control Flow
`AndIterator` keeps all children synchronized on the same doc ID, advances from the smallest estimated child, and multiplies child boosts. `OrIterator` yields the minimum current doc ID among children and advances all children at that ID, taking the maximum boost. `TrueIterator` produces the virtual range `[0, Size)`, while `FalseIterator` is permanently exhausted. `BoostIterator` delegates traversal and multiplies score, and `LimitIterator` decrements only when its current item is consumed. `Corpus` simplifies trees by dropping neutral true/false nodes, flattening nested AND/OR nodes, and preserving boost semantics around true nodes.

## Dependencies
The implementation uses the `Iterator` interface, `DocID`, LLVM STL helpers, and standard algorithms/assertions.

## Integration Points
Dex builds query plans in `Dex::fuzzyFind`, then calls `consume` on the root iterator. `PostingList` supplies leaf iterators that participate in the same interface.

## Risks
Correctness depends on every child iterator yielding strictly sorted doc IDs and respecting `consume` only for the current root document. The AND constructor calls `sync()` before sorting children by estimated size, so initial synchronization does not benefit from that ordering. `LimitIterator` is only correct when callers consume root results consistently, as documented.

## Test/Build Signals
Iterator unit tests should cover empty/single/multiple child simplification, nested AND/OR flattening, boost propagation, limit behavior inside larger trees, and `advanceTo` edge cases near exhaustion.
