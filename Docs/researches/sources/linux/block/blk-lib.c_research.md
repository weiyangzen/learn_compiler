# Research: sources/linux/block/blk-lib.c

## Purpose
This file provides generic helper routines for block-device maintenance operations that are expressed as bios rather than filesystem-level requests. It covers discard, write-zeroes, fallback zero-page writes, zeroout, and secure erase.

## Important APIs/Data Structures
The exported helpers are `__blkdev_issue_discard()`, `blkdev_issue_discard()`, `__blkdev_issue_zeroout()`, `blkdev_issue_zeroout()`, and `blkdev_issue_secure_erase()`. Internal helpers compute operation-specific limits such as `bio_discard_limit()` and `bio_write_zeroes_limit()`, allocate appropriately sized bios, and chain multiple bios together through `bio_chain_and_submit()`. The implementation primarily manipulates `struct bio`, `struct block_device`, and `struct blk_plug`.

## Control Flow
Discard and secure-erase helpers split a large logical request into device-sized bios, submit them under a plug, and wait for the tail bio if the synchronous wrapper is used. Zeroout first validates alignment and read-only state, then prefers hardware `REQ_OP_WRITE_ZEROES` when the queue advertises support; otherwise it falls back to constructing regular write bios filled from the kernel’s global zero folio. The non-waiting `__blkdev_issue_*` variants build or chain bios onto a caller-provided anchor, while the synchronous wrappers submit and translate support failures such as `-EOPNOTSUPP`.

## Dependencies
The code depends on queue limit accessors like `bdev_write_zeroes_sectors()` and `bdev_max_secure_erase_sectors()`, bio allocation/submission helpers, plugging, and folio helpers such as `largest_zero_folio()`. It assumes the target queue accurately reports runtime capabilities and alignment requirements.

## Integration Points
These helpers are the standard low-level building blocks used by higher block utilities, filesystems, and ioctls that need to punch holes, zero ranges, or securely erase sectors. Their behavior is shaped directly by queue limits, so they form a bridge from generic callers to device-specific capabilities and constraints.

## Risks
Capability changes at runtime are explicitly supported for write-zeroes, especially for SCSI devices that may discover unsupported hardware only after a failed command, so callers must handle fallback behavior carefully. Because the code emits loops of bios and relies on chaining semantics, mistakes in the anchoring logic could leak bios or report incomplete errors. Alignment validation is also critical: zeroout and secure erase reject misaligned requests early to prevent drivers from seeing illegal payload sizes.

## Test/Build Signals
Build signals include successful export of the helper symbols and resolution of bio, plug, and folio APIs. Runtime signals include correctly chunked bios under large zero/discard requests, `-EOPNOTSUPP` fallback for zeroing when hardware support disappears, and successful synchronous completion without read-only or alignment violations.
