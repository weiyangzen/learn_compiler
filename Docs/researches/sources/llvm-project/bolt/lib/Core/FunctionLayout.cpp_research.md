# Research: sources/llvm-project/bolt/lib/Core/FunctionLayout.cpp

## Purpose

This file implements fragmented function layout management. It stores a linear list of `BinaryBasicBlock *` values plus fragment metadata, supports insertion, erasure, repartitioning, layout-index updates, split detection, and edit-distance calculation.

## Important APIs and Data Structures

- `FunctionFragment` records its owning `FunctionLayout`, fragment number, start index, and size.
- `FunctionLayout::Blocks` is the single ordered block array shared by all fragments.
- `FunctionLayout::Fragments` stores heap-allocated `FunctionFragment` descriptors.
- Core APIs include `addFragment`, `addBasicBlock`, `insertBasicBlocks`, `eraseBasicBlocks`, `update`, `clear`, `updateLayoutIndices`, `getBasicBlockAfter`, `isSplit`, `getEditDistance`, and `findBasicBlockPos`.
- Copy/move constructors and assignments rebind fragment layout pointers to the new owning layout.

## Control Flow

A default layout starts with one main fragment. Adding a block appends it to `Blocks`, sets its layout index, and grows the last fragment. Insertions locate the insertion point, copy new blocks into the vector, assign the insertion fragment number and layout indices, enlarge that fragment, and shift later fragment start indexes. Erasure decrements fragment sizes, shifts starts by prior erased counts, removes blocks, deletes empty tail fragments, and recomputes all block indexes and fragment numbers.

`update` first checks whether both block order and existing block fragment numbers already match; if so it returns false. Otherwise it clears to a retained main fragment and rebuilds fragments according to each block's `FragmentNum`, adding empty fragments as necessary.

## Dependencies

The implementation depends on `FunctionLayout.h`, `BinaryBasicBlock`, LLVM STL extras, `ComputeEditDistance`, and standard algorithm/iterator utilities.

## Integration Points

`BinaryFunction` uses this layout to drive code emission, block iteration, branch direction decisions, split-function handling, and debug/exception range construction. `DynoStats` calls `updateLayoutIndices` before branch direction analysis. `Exceptions.cpp` iterates fragments to rebuild EH ranges. The retained main fragment in `clear` preserves original file-offset behavior for non-relocated, non-split functions.

## Risks

Fragment descriptors are manually allocated and deleted; assignment operators append copied fragments without first deleting existing ones, so self/overwrite usage needs scrutiny. `insertBasicBlocks` updates layout indices starting from `InsertAfter->getLayoutIndex()` rather than the next index before later recomputation, so callers should not depend on perfect intermediate indexes unless verified. Erasure only removes empty tail fragments, leaving empty middle fragments valid by design. All block pointers are non-owning and assume `BinaryBasicBlock` lifetimes are managed elsewhere.

## Test and Build Signals

Tests should cover copying/moving layouts, inserting at the beginning and after a block, erasing blocks across multiple fragments, removing tail fragments, preserving empty middle fragments, detecting split layouts, getting block-after with and without split boundaries, and `update` returning false for unchanged layouts. Sanitizer or valgrind coverage is useful for fragment ownership paths.
