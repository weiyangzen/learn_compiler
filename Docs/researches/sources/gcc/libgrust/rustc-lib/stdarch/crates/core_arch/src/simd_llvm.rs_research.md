# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/simd_llvm.rs

## Purpose
This file declares the raw LLVM SIMD platform intrinsics used by higher-level `core_arch` modules. It is the lowest-level generic SIMD binding layer in the listed subset.

## Important APIs/Data Structures
- `extern "platform-intrinsic"` declares comparison intrinsics: `simd_eq`, `simd_ne`, `simd_lt`, `simd_le`, `simd_gt`, `simd_ge`.
- Shuffle intrinsics include `simd_shuffle2`, `simd_shuffle4`, `simd_shuffle8`, `simd_shuffle16`, `simd_shuffle32`, `simd_shuffle64`, and `simd_shuffle128`.
- Lane manipulation intrinsics include `simd_insert`, `simd_extract`, and `simd_bitmask`.
- Arithmetic/bitwise intrinsics include `simd_add`, `simd_sub`, `simd_mul`, `simd_div`, `simd_shl`, `simd_shr`, `simd_and`, `simd_or`, `simd_xor`, plus saturating add/sub variants.
- Higher-level primitives include gather/scatter, reductions, selection, floating-point min/max, and math intrinsics such as `simd_fsqrt`, `simd_floor`, and `simd_fma`.

## Control Flow
- There is no Rust-side control flow: this file is purely a declaration surface.
- Callers in other modules provide the control flow, type selection, and safety invariants; this file only names the compiler intrinsics and their generic signatures.
- `#[rustc_args_required_const(2)]` on shuffle intrinsics and const-unstable markers on insert/extract communicate compile-time constraints to callers.

## Dependencies
- No local module dependencies are imported; this file stands alone as a foreign intrinsic declaration block.
- It is consumed by `simd.rs`, `v64.rs`, `powerpc/vsx.rs`, `powerpc/altivec.rs`, and `wasm32/simd128.rs` in the listed set.

## Integration Points
- This is the generic backend abstraction underneath most of the listed architecture-specific files.
- Internal SIMD storage types from `simd.rs` are the usual argument/result carriers for these intrinsics.
- Architecture wrappers often combine `transmute` with one of these intrinsics to expose stable or unstable arch APIs.

## Risks
- These declarations are compiler-coupled: name mismatches or signature drift between Rust and LLVM would break large parts of the SIMD stack.
- The generic signatures provide little static semantic guidance; misuse in callers can compile but produce wrong code or UB.
- Because there is no Rust implementation fallback, portability and behavior are fully dependent on compiler support.

## Test/Build Signals
- No local tests or `assert_instr` annotations exist here.
- Two intrinsics, `simd_insert` and `simd_extract`, are marked `#[rustc_const_unstable]`, which is a useful signal that compile-time evaluation support exists but remains an internal unstable surface.
