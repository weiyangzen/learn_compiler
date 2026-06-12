# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/aes.rs

## Purpose
This file provides the x86 AES-NI intrinsic wrappers for 128-bit integer vectors. It exposes one-round encrypt/decrypt helpers, the inverse mix-columns transform, and key-generation assistance.

## Important APIs/Data Structures
- Uses `crate::core_arch::x86::__m128i` as the data carrier for AES state and round keys.
- Foreign bindings:
  - `aesdec`
  - `aesdeclast`
  - `aesenc`
  - `aesenclast`
  - `aesimc`
  - `aeskeygenassist`
- Public APIs:
  - `_mm_aesdec_si128`
  - `_mm_aesdeclast_si128`
  - `_mm_aesenc_si128`
  - `_mm_aesenclast_si128`
  - `_mm_aesimc_si128`
  - `_mm_aeskeygenassist_si128`

## Control Flow
- The round-operation wrappers are pure one-line forwarders from Rust to the LLVM AES-NI intrinsics.
- `_mm_aeskeygenassist_si128` is the only function with meaningful Rust-side control flow: it wraps the intrinsic in a local macro and uses `constify_imm8!` so the round constant is forced into an immediate form suitable for codegen.
- All public functions require `#[target_feature(enable = "aes")]`.

## Dependencies
- Depends on `__m128i` from the x86 module.
- Uses LLVM x86 AES intrinsics via an `extern "C"` block.
- Uses test helpers `stdarch_test::assert_instr` and `stdarch_test::simd_test`.
- Relies on the crate macro `constify_imm8!` for the keygen-assist immediate argument.

## Integration Points
- This file is part of the public x86 SIMD/intrinsic surface and maps closely to the C header `wmmintrin.h`.
- It works alongside the rest of the x86 vector API because inputs and outputs are ordinary `__m128i` values.
- The test code uses `_mm_set_epi64x` and `assert_eq_m128i`, tying AES-NI into the broader x86 vector helper ecosystem.

## Risks
- Correctness depends on strict backend lowering of the LLVM AES intrinsics to the intended AES-NI instructions.
- `_mm_aeskeygenassist_si128` depends on immediate-constant handling; if the constification machinery changes, codegen quality or validity can regress.
- These wrappers are safe only under the CPU feature contract; running on hardware without AES support is invalid.

## Test/Build Signals
- Every public function has an `assert_instr` marker and is stable since `1.27.0`.
- The local `tests` module uses `#[simd_test(enable = "aes")]` and checks output bit patterns against published reference values for all six APIs.
