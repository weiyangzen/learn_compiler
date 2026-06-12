# Research: sources/llvm-project/clang-tools-extra/clangd/index/dex/Iterator.h

## Purpose
This header defines the iterator abstraction used to evaluate Dex query trees over sorted symbol document IDs. It provides the common traversal, boosting, and factory interfaces used by the inverted index.

## Important APIs/Data Structures
`DocID` is a `uint32_t` position in the quality-sorted symbol corpus. `Iterator` declares `reachedEnd`, `advance`, `advanceTo`, `peek`, `consume`, `estimateSize`, `kind`, and stream dumping. `Iterator::Kind` identifies AND, OR, TRUE, FALSE, and generic nodes for optimization. `Corpus` stores corpus size and creates composite iterators, virtual all/none iterators, boost wrappers, and limit wrappers.

## Control Flow
Callers build an iterator tree from posting-list leaves and `Corpus` operators. They then repeatedly inspect `peek`, call `consume` to collect the current doc's boost, and call `advance`. `advanceTo` supports efficient synchronization in AND and OR nodes.

## Dependencies
The header only depends on LLVM raw streams plus standard memory/vector/algorithm facilities, keeping query execution decoupled from Dex's symbol and token types.

## Integration Points
`PostingList::iterator` creates leaf implementations of this interface. `Dex::fuzzyFind` creates trees with `Corpus::intersect`, `unionOf`, `boost`, and `limit`, and `Iterator.cpp` supplies the concrete classes.

## Risks
The API relies on caller discipline: most methods require `reachedEnd() == false`, and `consume` must only be called for children that actually contain the current document. Incorrect custom iterator implementations can corrupt boost computation or break sorted traversal assumptions.

## Test/Build Signals
Tests should validate interface contracts through composite iterator behavior, especially `advanceTo`, estimate sizes, stream dumps for diagnostics, and neutral-element simplifications in `Corpus`.
