# Research: sources/gcc/libgrust/rustc-lib/core/src/task/mod.rs

## Purpose
This module assembles the libcore task/futures polling surface. It binds together the `Poll` type, wake machinery, and the `ready!` helper macro under `core::task`.

## Important APIs/Data Structures
- `pub use self::poll::Poll;` exports the async readiness enum implemented in `task/poll.rs`.
- `pub use self::wake::{Context, RawWaker, RawWakerVTable, Waker};` exports the task wakeup ABI and safe wrapper types.
- `pub use ready::ready;` exports the unstable `ready!` macro from `task/ready.rs`.
- Private submodules are `poll`, `wake`, and `ready`.

## Control Flow
- There is no runtime logic in this file. Its role is compile-time wiring: declare submodules, then selectively re-export their public items with stability attributes.
- The file establishes `core::task` as the canonical integration surface used by futures and executors.

## Dependencies
- Depends directly on `task/poll.rs`, `task/wake.rs`, and `task/ready.rs`.
- Uses only module and re-export mechanics; no additional crate imports are needed.

## Integration Points
- Downstream futures code typically imports from `core::task` rather than from individual submodules, so this file defines the ergonomic public entry point.
- `Future::poll` signatures in libcore/liballoc/libstd conceptually integrate through the `Poll` and `Context` types surfaced here.

## Risks
- The main risk is API-surface drift: incorrect re-exports or changed stability attributes would break a large amount of async-facing code.
- Because this file centralizes the task namespace, missing a re-export can make a valid implementation effectively unreachable.

## Test/Build Signals
- Build validity depends on all three submodules typechecking and on exported item names matching external expectations.
- Stability annotations show the core futures API stabilized in 1.36.0, while `ready!` remains feature-gated and therefore should not be assumed in stable builds.
