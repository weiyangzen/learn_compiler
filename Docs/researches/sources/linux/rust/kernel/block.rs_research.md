# Research: sources/linux/rust/kernel/block.rs

## Purpose

This file is the top-level Rust block-layer module. It exposes the blk-mq submodule and constants describing sector and page-sector sizing from C bindings.

## Important APIs/data structures

- `pub mod mq` exposes block multi-queue abstractions.
- `SECTOR_MASK`, `SECTOR_SHIFT`, `SECTOR_SIZE`, and `PAGE_SECTORS_SHIFT` mirror C constants from `bindings`.

## Control flow

There is no runtime control flow. The file is a module and constant declaration layer.

## Dependencies

It depends on generated `bindings` for block size constants and on `block/mq.rs` for the blk-mq implementation.

## Integration points

Other Rust kernel modules can import `kernel::block::*` constants for sector arithmetic and `kernel::block::mq::*` for block driver implementation.

## Risks

The constants must stay consistent with C headers. Any mismatch would affect sector/page conversion logic in callers, but this file delegates values directly to bindings.

## Test/build signals

No tests are defined locally. Build success requires the C binding constants and `mq` module to be available.
