# Research: sources/linux/rust/kernel/sync/completion.rs

## Purpose

This file wraps Linux completions for Rust. A `Completion` lets one context signal that work is done and lets other contexts wait for that signal.

## Important APIs and Data Structures

`Completion` is a pinned wrapper around `bindings::completion` stored in `Opaque`. It exposes `new`, `complete_all`, and `wait_for_completion`, and is marked `Send` and `Sync`.

## Control Flow

`Completion::new` returns a pin initializer that calls `init_completion` on uninitialized storage. `complete_all` forwards to the C completion API and wakes all current and future waiters. `wait_for_completion` blocks uninterruptibly until completion is signaled.

## Dependencies

The module depends on `bindings`, the kernel prelude and pin initialization helpers, and `Opaque` for C storage.

## Integration Points

The documentation example uses `Completion` inside an `Arc`-owned work item. Workqueue code calls `complete_all` when processing finishes, while another method waits before continuing. Similar patterns apply to driver probe, teardown, or asynchronous firmware/hardware operations.

## Risks

`wait_for_completion` is blocking and uninterruptible, so it must only be used from sleepable contexts. `complete_all` makes the completion permanently done; users needing reusable completions would need additional API not present here.

## Test and Build Signals

The file includes a workqueue-based doctest example. Build validation depends on pin initialization and generated completion bindings.
