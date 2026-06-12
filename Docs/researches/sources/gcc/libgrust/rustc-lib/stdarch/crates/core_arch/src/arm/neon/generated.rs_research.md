# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/arm/neon/generated.rs

## Purpose

This file is an auto-generated ARM NEON intrinsic wrapper module inside Rust's `core_arch` support used by `libgrust`'s vendored `stdarch` code. It exposes stable Rust-facing `pub unsafe fn` wrappers for a focused subset of NEON vector operations over signed integers, unsigned integers, and `f32` lane vectors. The header explicitly marks it as generated from `crates/stdarch-gen/neon.spec`, so this file is a build artifact checked into source control rather than the canonical specification.

Within this generated unit, the implemented operation families are:

- Bitwise logic: `vand*`, `vorr*`, `veor*`
- Comparisons: `vceq*`, `vcgt*`, `vclt*`, `vcle*`, `vcge*`
- Saturating arithmetic: `vqsub*`, `vqadd*`
- Halving / rounding-halving arithmetic: `vhadd*`, `vrhadd*`, `vhsub*`
- Standard arithmetic: `vmul*`, `vsub*`

The file also embeds a `#[cfg(test)]` test module with per-intrinsic behavioral checks.

## Important APIs/Data Structures

The public API surface is a large family of `pub unsafe fn` wrappers named after ARM NEON intrinsics. Naming is systematic:

- Base opcode family such as `vand`, `vceq`, `vqadd`, `vhsub`
- Optional `q` suffix for 128-bit vectors (`int8x16_t`, `uint32x4_t`, etc.) versus non-`q` 64-bit vectors (`int8x8_t`, `uint32x2_t`, etc.)
- Element type suffixes such as `_s8`, `_u16`, `_f32`

Key vector types come from `use super::*;` and include:

- Signed integer vectors: `int8x8_t`, `int16x4_t`, `int32x2_t`, `int64x1_t` and `q` variants
- Unsigned integer vectors: `uint8x8_t`, `uint16x4_t`, `uint32x2_t`, `uint64x1_t` and `q` variants
- Floating vectors: `float32x2_t`, `float32x4_t`

The implementation relies on two internal API styles:

- Generic SIMD helpers such as `simd_and`, `simd_or`, `simd_xor`, `simd_eq`, `simd_gt`, `simd_lt`, `simd_le`, `simd_ge`, `simd_mul`, and `simd_sub`
- `extern "C"` declarations linked directly to LLVM NEON intrinsics, e.g. `llvm.arm.neon.vqaddu.v4i16`, `llvm.aarch64.neon.sqadd.v8i16`, for operations not expressed through the generic `simd_*` surface

Test-only data structures come from `crate::core_arch::simd::*` and are used with `transmute` to move between public NEON wrapper types and concrete SIMD lane constructors such as `u8x16::new(...)`.

## Control Flow

Control flow is intentionally shallow and repetitive because this is generated glue code rather than algorithmic logic.

Each production intrinsic follows one of two patterns:

1. Attribute-gated wrapper around a generic SIMD primitive.
   Example shape:
   - `#[inline]`
   - `#[target_feature(enable = "neon")]`
   - `#[cfg_attr(target_arch = "arm", target_feature(enable = "v7"))]`
   - optional per-arch `assert_instr(...)` test attributes
   - single-expression body such as `simd_and(a, b)` or `simd_mul(a, b)`

2. Attribute-gated wrapper around an internal LLVM intrinsic binding.
   Example shape:
   - same feature-gating attributes
   - local `extern "C"` block with per-arch `link_name`
   - immediate call through to the declared symbol

The second form is used for operations whose semantics depend on saturating or halving behavior that the generic `simd_*` helpers do not model directly, including `vqsub*`, `vhadd*`, `vrhadd*`, `vqadd*`, and `vhsub*`.

The file-level execution split is:

- Lines near the top through line 2462: intrinsic wrapper definitions
- From `#[cfg(test)] mod test` onward: architecture-gated unit tests

The test module follows a repeatable control flow:

1. Construct expected lane values with concrete SIMD tuple types.
2. `transmute` them into the NEON wrapper argument types.
3. Call the intrinsic under `#[simd_test(enable = "neon")]`.
4. `transmute` the result back.
5. `assert_eq!` against expected values.

Comparison tests verify NEON mask conventions by expecting all-ones lanes such as `0xFF`, `0xFF_FF`, or `0xFF_FF_FF_FF`.

## Dependencies

Direct dependencies visible in this file are:

- Parent `arm::neon` module definitions via `use super::*`
- Rust compiler SIMD intrinsics exposed as `simd_*` helpers
- LLVM backend intrinsic symbol names selected with `#[cfg_attr(..., link_name = ...)]`
- `stdarch_test::assert_instr` for codegen-sensitive tests
- `stdarch_test::simd_test` for runtime SIMD test gating
- `crate::core_arch::simd::*` and `std::mem::transmute` inside tests

The generation note creates an implicit dependency on:

- `crates/stdarch-gen/neon.spec`
- The `stdarch-gen` code generator

That dependency matters operationally because local edits to this file are expected to be overwritten on regeneration.

## Integration Points

This module integrates at several layers:

- Upward into Rust's ARM NEON API surface, where callers use these functions as the low-level per-intrinsic entry points.
- Sideways with shared vector type aliases defined by the surrounding `arm::neon` module.
- Downward into LLVM, where some wrappers resolve to exact backend intrinsic names that differ between 32-bit ARM and AArch64.
- Into the test harness, where `assert_instr` verifies emitted instructions like `vand`, `and`, `vqadd.u16`, `uqadd`, `vmul.f32`, or `fmul` depending on target architecture.

The target gating is an important integration contract:

- All functions require `neon`
- 32-bit ARM additionally requires `v7`
- Test instruction mnemonics vary by `target_arch = "arm"` versus `target_arch = "aarch64"`

This means correctness is split between semantic behavior and backend code generation consistency across the two ARM families.

## Risks

- Generated-source risk: any manual modification here can drift from `neon.spec` and will likely be lost during regeneration.
- Backend binding risk: the `extern "C"` wrappers depend on exact LLVM intrinsic symbol spelling and vector-shape selection; a typo or generator bug would compile-break or silently miscompile architecture-specific paths.
- Unsafe API risk: every public function is `unsafe`, so misuse is pushed to callers, especially around target-feature requirements.
- Feature-gating risk: calling these wrappers on unsupported hardware or without correct compilation flags is undefined behavior; the file itself does not perform runtime checks.
- Type/mask convention risk: comparison intrinsics return unsigned mask vectors even for signed and floating comparisons, which is correct for NEON but easy for higher layers to misinterpret.
- Test coverage scope risk: tests are representative and repetitive, but still only cover the generated subset in this file; they do not prove the generator is correct for unlisted intrinsics outside this module.

## Test/Build Signals

Signals present in the file indicate both generation discipline and verification intent:

- The header documents the regeneration command using `cargo run -p stdarch-gen -- crates/stdarch-gen/neon.spec`.
- `#[cfg_attr(all(test, target_arch = "..."), assert_instr(...))]` attaches codegen expectations for each wrapper.
- The in-file `#[cfg(test)] mod test` provides runtime-style SIMD validation for the same intrinsic families.
- `#[simd_test(enable = "neon")]` ensures tests only run in an environment configured for NEON support.
- The combination of lane-wise expected values and instruction assertions means builds are intended to catch both semantic regressions and backend lowering regressions.

There are no standalone build scripts or checklist mutations in this file; its strongest build signal is that it is generated, target-feature-gated, and self-tested within the same source unit.
