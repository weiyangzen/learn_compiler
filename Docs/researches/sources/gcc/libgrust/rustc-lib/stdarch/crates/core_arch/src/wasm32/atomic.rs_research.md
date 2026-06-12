# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/wasm32/atomic.rs

## Purpose
This file exposes WebAssembly threads-proposal atomic wait/notify intrinsics for wasm32. It is a narrow unstable wrapper layer around LLVM wasm atomic operations.

## Important APIs/Data Structures
- Foreign bindings: `llvm_atomic_wait_i32`, `llvm_atomic_wait_i64`, and `llvm_atomic_notify`.
- Public APIs:
  - `memory_atomic_wait32(ptr: *mut i32, expression: i32, timeout_ns: i64) -> i32`
  - `memory_atomic_wait64(ptr: *mut i64, expression: i64, timeout_ns: i64) -> i32`
  - `memory_atomic_notify(ptr: *mut i32, waiters: u32) -> u32`
- The return codes for the wait functions are part of the API contract: wakeup, mismatch, or timeout.

## Control Flow
- Each public function is a direct wrapper around one LLVM intrinsic.
- There is no branching in the Rust implementations; all semantics are delegated to the wasm atomic instructions.
- Compile-time gating is important here: the entire module is under `#![cfg(any(target_feature = "atomics", doc))]`.

## Dependencies
- Uses raw foreign functions with `#[link_name = "llvm.wasm.atomic.*"]`.
- Test-only dependency is `stdarch_test::assert_instr`.
- Re-exported from `wasm32/mod.rs` when the `atomics` target feature is active.

## Integration Points
- This is the wasm threads-specific companion to `wasm32/memory.rs` and `wasm32/simd128.rs`.
- It forms part of the public `core_arch::arch::wasm32` API only on atomics-enabled builds.
- The functions are intended for code that coordinates with shared linear memory and wasm threading semantics.

## Risks
- All APIs are `unsafe` and operate on raw pointers into wasm linear memory; callers must uphold validity and synchronization requirements.
- The file comments explicitly note instability in the underlying WebAssembly specification, so signatures and semantics may still be evolving.
- Availability is narrower than ordinary target-feature-gated intrinsics because the standard library itself must be built with atomics support.

## Test/Build Signals
- Each function carries an `assert_instr` marker for the expected wasm atomic instruction.
- There is no local `tests` module.
- Build inclusion is gated by `target_feature = "atomics"` or documentation builds.
