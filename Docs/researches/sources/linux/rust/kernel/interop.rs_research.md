# Research: sources/linux/rust/kernel/interop.rs

## Purpose
This file defines the top-level namespace for low-level Rust/C interop utilities. It is intentionally not a general driver-facing API.

## Important APIs and Data Structures
- `pub mod list` exposes C `list_head` interop helpers.

## Control Flow
There is no runtime control flow. The file only declares a submodule.

## Dependencies
It depends on the sibling `interop/list.rs` implementation.

## Integration Points
Low-level wrappers that must inspect C-owned intrusive lists import through `kernel::interop::list`. The GPU buddy allocator uses this path for allocated block iteration.

## Risks
The module documentation explicitly warns that these helpers are for C interop, not a Rust-native linked list. Overexposing this namespace could encourage direct driver use where a safe Rust list abstraction would be better.

## Test/Build Signals
Build signal is successful module inclusion. Behavioral signals live in `interop/list.rs`.
