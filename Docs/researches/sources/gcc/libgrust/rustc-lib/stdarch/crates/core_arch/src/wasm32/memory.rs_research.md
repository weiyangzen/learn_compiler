# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/wasm32/memory.rs

## Purpose
This file wraps the core wasm linear-memory sizing and growth instructions for the public `wasm32` arch API.

## Important APIs/Data Structures
- Foreign bindings:
  - `llvm_memory_grow(mem: i32, pages: i32) -> i32`
  - `llvm_memory_size(mem: i32) -> i32`
- Public stable APIs:
  - `memory_size(mem: u32) -> usize`
  - `memory_grow(mem: u32, delta: usize) -> usize`
- Both APIs model memory indices even though current wasm only supports index `0`.

## Control Flow
- Each function first checks whether `mem != 0`.
- On nonzero memory indices, the function unconditionally calls `crate::intrinsics::abort()`.
- Otherwise the call forwards to the corresponding LLVM wasm intrinsic and converts the result to `usize`.
- `memory_grow` preserves wasm’s failure signaling by casting the intrinsic’s signed result through `isize` to `usize`, letting `-1` surface as `usize::MAX`.

## Dependencies
- Uses `llvm.wasm.memory.grow.i32` and `llvm.wasm.memory.size.i32`.
- Uses `crate::intrinsics::abort()` for the unsupported nonzero-memory case.
- Test-only dependency is `stdarch_test::assert_instr`.

## Integration Points
- Re-exported by `wasm32/mod.rs`, making it part of the public wasm32 intrinsic namespace.
- Complements `wasm32/atomic.rs` for low-level memory coordination and `wasm32/simd128.rs` for vector operations on the same target.

## Risks
- The API exposes a forward-compatible memory index argument, but current behavior is intentionally abortive for nonzero values; callers cannot probe multiple memories safely yet.
- `delta` is a `usize` but is cast to `i32` before the intrinsic call, so extremely large host-side values would truncate semantically to the wasm operand width.
- These functions reflect wasm runtime semantics directly, including grow failure behavior.

## Test/Build Signals
- Both functions are marked `#[stable(feature = "simd_wasm32", since = "1.33.0")]`.
- `assert_instr` is used for both `memory.size` and `memory.grow` with `mem = 0`.
- There is no local `tests` module.
