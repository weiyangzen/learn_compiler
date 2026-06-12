# Research: sources/llvm-project/libc/test/src/__support/block_test.cpp

## Purpose
This file tests the low-level heap `Block` metadata structure used to carve, split, align, allocate, and merge memory regions.

## Important APIs/Data Structures
The main type is `LIBC_NAMESPACE::Block`. Important APIs include `Block::init`, `split`, `next`, `prev_free`, `outer_size`, `inner_size`, `usable_space`, `from_usable_space`, `mark_used`, `mark_free`, `merge_next`, `allocate`, `min_size_for_allocation`, `prev_possible_block_start`, and alignment helpers. Tests use `cpp::array`, `cpp::span`, `cpp::byte`, and `Block::MIN_ALIGN`/`PREV_FIELD_SIZE`.

## Control Flow
Initialization tests create aligned and intentionally unaligned byte arrays and verify first and sentinel block layout. Split tests cover aligned, unaligned, mid-block, too-large, no-header-space, minimal first/second blocks, and used-block rejection. Merge tests validate merging with next free block and refusal for used or terminal blocks. Allocation tests iterate sizes and alignments, then inspect previous/aligned/next block outputs and remerge split pieces.

## Dependencies
It depends on `CPP/array.h`, `CPP/bit.h`, `CPP/span.h`, `block.h`, libc `memcpy`, and the unit test framework.

## Integration Points
`Block` is the metadata primitive for freelist heap allocation. Correct block splitting and alignment are prerequisites for `FreeListHeap`, `FreeStore`, `FreeList`, and `FreeTrie` tests.

## Risks
These tests inspect internal layout and pointer relationships, so representation changes require test updates. The tests use stack byte arrays and synthetic sizes, not actual process heap regions. They do not cover concurrent allocator use.

## Test/Build Signals
Passing confirms block initialization, layout accounting, split/merge invariants, usable-space conversion, and aligned allocation partitioning work across boundary cases.
