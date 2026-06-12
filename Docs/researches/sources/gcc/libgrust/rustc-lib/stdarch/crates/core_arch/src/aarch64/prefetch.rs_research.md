# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/aarch64/prefetch.rs

## Purpose
This file exposes the AArch64 prefetch intrinsic wrapper `_prefetch`, mapping ACLE-style read/write and locality selectors onto LLVM's generic `llvm.prefetch` intrinsic.

## Important APIs/Data Structures
- Constants encode the supported argument domain:
  - `_PREFETCH_READ`, `_PREFETCH_WRITE`
  - `_PREFETCH_LOCALITY0` through `_PREFETCH_LOCALITY3`
- `extern "C" { #[link_name = "llvm.prefetch"] fn prefetch(...) }` is the backend entry point.
- `pub unsafe fn _prefetch(p: *const i8, rw: i32, locality: i32)` is the public API.

## Control Flow
- `_prefetch` is `#[rustc_args_required_const(1, 2)]`, so `rw` and `locality` must be compile-time constants.
- A local `pref!` macro matches the `(rw, locality)` pair and expands to one of eight `prefetch` calls with cache type fixed to `1` for data cache.
- Invalid pairs fall into a `panic!`, making argument misuse fail fast in test or non-optimized contexts.

## Dependencies
- Depends only on the LLVM intrinsic `llvm.prefetch`.
- Under tests it uses `stdarch_test::assert_instr` to tie specific argument combinations to specific `prfm` encodings.

## Integration Points
- Lives under the AArch64 `core_arch` module and provides one of the non-NEON memory-system hint intrinsics.
- The constants are the intended call-site contract for any higher-level wrapper or direct intrinsic use.

## Risks
- The API is unsafe because it accepts a raw pointer and emits a hardware hint against that address.
- The runtime `panic!` path is a last-resort guard; callers are expected to stay within the documented constant set.
- This wrapper is AArch64-specific and hardcodes data-cache behavior, so it is not a general-purpose prefetch abstraction.

## Test/Build Signals
- `assert_instr` annotations cover all eight legal `(rw, locality)` combinations and verify the exact `prfm` mnemonic generated.
- `rustc_args_required_const` is a strong build-time signal that this API is designed for constant-folded codegen rather than dynamic policy selection.
