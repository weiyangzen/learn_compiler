# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/acle/simd32.rs

## Purpose
This module implements a substantial subset of ACLE 32-bit SIMD intrinsics for packed byte and halfword arithmetic on AArch32, including saturating operations, halving operations, pairwise add/subtract patterns, byte selection by GE flags, and dual 16-bit multiply variants.

## Important APIs/Data Structures
- `types!` defines packed wrappers:
  - `int8x4_t`
  - `uint8x4_t`
- Imports `int16x2_t` from `acle::dsp`, reusing that file’s packed-halfword representation.
- `dsp_call!` is the core helper macro that transmutes packed vector wrappers to `i32`, calls an LLVM intrinsic, and transmutes the result back.
- Public intrinsic families include:
  - saturating packed arithmetic: `__qadd8`, `__qsub8`, `__qadd16`, `__qsub16`, `__qasx`, `__qsax`
  - signed/unsigned packed arithmetic with GE side effects: `__sadd8`, `__sadd16`, `__sasx`, `__ssub8`, `__usub8`
  - halving operations: `__shadd8`, `__shadd16`, `__shsub8`, `__shsub16`
  - byte selection: `__sel`
  - dual multiply and multiply-accumulate: `__smlad`, `__smlsd`, `__smuad`, `__smuadx`, `__smusd`, `__smusdx`
  - absolute-difference accumulation: `__usad8`, `__usada8`

## Control Flow
- Most wrappers are direct one-line adapters around an LLVM intrinsic via `dsp_call!` or `transmute`.
- `__usada8` is implemented compositionally by calling `__usad8(a, b) + c`.
- `__sel` is semantically special because it relies on the GE bits in APSR having been set by prior packed arithmetic; the wrapper itself only emits the `sel` instruction.
- Tests validate semantics with generic SIMD constructors, often using a prior arithmetic call to establish GE state before checking `__sel`.

## Dependencies
- Depends on LLVM intrinsics in the `llvm.arm.*` namespace.
- Uses `crate::mem::transmute`.
- Reuses `int16x2_t` from `acle::dsp`, creating a direct dependency between the two ACLE packed-data modules.
- Tests depend on `stdarch_test::{assert_instr, simd_test}` and generic SIMD constructors from `crate::core_arch::simd`.

## Integration Points
- Conditionally re-exported by `acle/mod.rs` for supported non-AArch64 targets.
- Builds on `dsp.rs` types and complements `registers` support by relying on architecture-defined APSR GE/Q side effects rather than exposing those bits directly.

## Risks
- The implementation depends heavily on `transmute`, so packed-wrapper layout must exactly match the backend `i32` view.
- Several documented equations in comments appear copy/paste-imprecise for some wrappers, so the executable code and tests are more trustworthy than the prose.
- Operations involving APSR GE or Q flags have hidden side effects not represented in the function signatures, which can surprise users expecting pure value transforms.
- The top-of-file checklist shows many unimplemented ACLE SIMD32 intrinsics, so the module is substantial but incomplete.

## Test/Build Signals
- Nearly every wrapper has `assert_instr`, tying semantics to a concrete ARM instruction.
- The test suite is broad and covers saturating, halving, multiply, selection, and absolute-difference behavior.
- Presence of many unchecked checklist items indicates this module is under active incremental expansion rather than finished coverage.
