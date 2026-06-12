# Research: sources/llvm-project/bolt/include/bolt/Core/FunctionLayout.h

## Purpose
`FunctionLayout.h` declares the representation of a BOLT function's basic-block order, including fragmented layouts. It supports hot/cold or multi-fragment code placement where blocks within each fragment are contiguous but fragments may be emitted in separate regions or sections.

## Important APIs and Data Structures
`FragmentNum` is a small typed wrapper around an unsigned fragment number, with predefined `main`, `cold`, and `warm` values. `FunctionFragment` represents a contiguous subset of blocks and stores fragment number, start index, size, output address, image address/size, and file offset. It exposes iterators and metadata accessors.

`FunctionLayout` owns `Fragments` and a single contiguous `Blocks` vector. It exposes fragment and block iterators, `addFragment`, `getFragment`, `getMainFragment`, `getSplitFragments`, `findFragment`, `addBasicBlock`, `insertBasicBlocks`, `eraseBasicBlocks`, `updateLayoutIndices`, `update`, `clear`, `getBasicBlockAfter`, `isSplit`, `getEditDistance`, and `isHotColdSplit`.

## Control Flow
Passes build or mutate block order through `FunctionLayout`. Fragments point into contiguous block storage by start index and size, so after insertions, erasures, or layout replacement, `updateLayoutIndices` synchronizes block and fragment metadata. `update` infers fragment assignment from each block's self-identifying fragment number and reports whether the order changed.

## Dependencies
The header depends on LLVM `ArrayRef`, `DenseSet`, `SmallVector`, iterator helpers, and BOLT `BinaryFunction`/`BinaryBasicBlock` declarations.

## Integration Points
Function layout is central to block reordering, hot/cold splitting, emission address assignment, file offset tracking, and CFG-sensitive passes. `BinaryFunction` users can iterate blocks through this layout, though the comments advise newer code to prefer fragments or `BinaryFunction` iterators rather than `blocks()` when split layout matters.

## Risks
The design intentionally keeps blocks contiguous across fragments for compatibility, which can hide split boundaries from code that blindly iterates `blocks()`. Fragment start/size metadata must stay synchronized after every mutation. `getBasicBlockAfter(BB)` performs linear lookup, so iterator-based APIs are preferred in hot paths. Some clients only support two fragments, making `isHotColdSplit` an important compatibility gate.

## Test and Build Signals
Relevant signals include block reordering tests, hot/cold splitting tests, function emission address/file-offset tests, and CFG transformations that erase or insert blocks. Assertions about at least one fragment or invalid block positions are useful failure indicators.
