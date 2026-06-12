# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/aarch64/tme.rs

## Purpose
This file implements AArch64 Transactional Memory Extension intrinsics, exposing the core transaction lifecycle operations and the bitmask constants needed to interpret failure codes.

## Important APIs/Data Structures
- Backend intrinsics:
  - `llvm.aarch64.tstart`
  - `llvm.aarch64.tcommit`
  - `llvm.aarch64.tcancel`
  - `llvm.aarch64.ttest`
- Public constants describe status and failure bits, including `_TMSTART_SUCCESS`, `_TMFAILURE_REASON`, `_TMFAILURE_RTRY`, `_TMFAILURE_MEM`, `_TMFAILURE_ERR`, and related masks.
- Public APIs:
  - `__tstart() -> u64`
  - `__tcommit()`
  - `__tcancel(imm0: u64)`
  - `__ttest() -> u64`

## Control Flow
- `__tstart` returns `0` on success and otherwise surfaces the backend failure code directly.
- `__tcommit` and `__ttest` are straight wrappers around the LLVM intrinsics.
- `__tcancel` requires a constant immediate and routes the value through `constify_imm8!`, ensuring codegen emits an instruction-form immediate instead of a dynamic operand.
- Tests exercise retry loops around `__tstart`, then observe commit, cancel rollback, and nested-depth behavior through repeated attempts.

## Dependencies
- Depends on AArch64-specific LLVM intrinsics.
- Uses the shared `constify_imm8!` macro for immediate selection.
- Test code uses `stdarch_test::{assert_instr, simd_test}` and imports the AArch64 module namespace.

## Integration Points
- This module is part of the non-NEON AArch64 intrinsic surface.
- Callers are expected to combine the exported failure-bit constants with `__tstart` return codes to implement retry or fallback logic.

## Risks
- Transactional memory is highly hardware- and environment-sensitive; semantics depend on CPU support, nesting limits, interrupts, and conflicts that are outside this wrapper.
- `__tcancel` accepts a raw code and only constrains instruction encoding, not higher-level policy correctness.
- Test loops rely on retry behavior and may not strongly characterize rare failure modes or implementation-defined abort reasons.

## Test/Build Signals
- Every API is gated with `#[target_feature(enable = "tme")]`.
- `assert_instr` checks that wrappers lower to `tstart`, `tcommit`, `tcancel`, and `ttest`.
- The `simd_test(enable = "tme")` coverage indicates runtime feature-aware tests, not just compilation checks.
