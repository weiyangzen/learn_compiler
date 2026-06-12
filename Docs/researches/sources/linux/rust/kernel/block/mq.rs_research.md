# Research: sources/linux/rust/kernel/block/mq.rs

## Purpose

This file defines the public module surface and documentation for Rust blk-mq block driver support. It explains how a Rust block driver wires together operations, tag sets, generated disks, and request completion.

## Important APIs/data structures

- Public submodule `gen_disk` contains `GenDiskBuilder` and `GenDisk`.
- Private submodules `operations`, `request`, and `tag_set` implement the trait/vtable, request wrapper, and tag-set wrapper.
- Re-exports expose `Operations`, `Request`, and `TagSet`.

## Control flow

The documented driver flow is: implement `Operations`, create a pinned `TagSet<T>`, build a `GenDisk<T>` through `GenDiskBuilder`, and complete every queued `Request` with an end method or completion callback. The module itself contains no executable flow beyond module declarations.

## Dependencies

The file depends on its sibling modules and the block layer C concepts described in `include/linux/blk-mq.h` and `include/linux/blkdev.h`.

## Integration points

This module is the user-facing namespace for Rust blk-mq drivers. The example shows integration with `Arc<TagSet<_>>`, `ARef<Request<_>>`, and the `#[vtable]` macro. It also documents the Rust-specific in-flight request refcounting requirement needed for sound tag-to-request conversion.

## Risks

The core risk is user driver misuse: a queued request must be ended, and drivers must respect `ARef<Request>` ownership while hardware I/O is in flight. Because the actual implementation is split across sibling files, this module's documentation must stay synchronized with those safety rules.

## Test/build signals

No tests are defined in this file. Its doctest-style example demonstrates the intended build shape for a minimal block driver.
