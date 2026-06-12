# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/mod.rs

## Purpose
This file is the root of the x86/x86_64 intrinsic module. It defines the canonical SIMD register wrapper types, internal conversion traits, mask and enum aliases, and the module/re-export graph that assembles the x86 intrinsic API surface.

## Important APIs/Data Structures
- Public vector register wrappers: `__m128i`, `__m128`, `__m128d`, `__m256i`, `__m256`, `__m256d`, `__m512i`, `__m512`, `__m512d`.
- Public alias types: `__mmask16`, `__mmask8`, `_MM_CMPINT_ENUM`, `_MM_MANTISSA_NORM_ENUM`, `_MM_MANTISSA_SIGN_ENUM`, `_MM_PERM_ENUM`.
- Internal conversion traits: `m128iExt`, `m256iExt`, `m128Ext`, `m256Ext`, `m512iExt`, `m512Ext`, `m512dExt`.
- `ud2() -> !` provides an explicit trap/abort intrinsic.

## Control Flow
- The `types!` macro block declares the SIMD wrapper structs and associated documentation.
- Internal traits expose `as_*` conversion helpers built on `transmute`.
- The bottom half of the file declares submodules and re-exports them into the top-level x86 namespace.
- `ud2()` is a one-line call to `intrinsics::abort()` and is annotated for `ud2` codegen.

## Dependencies
- `crate::{intrinsics, marker::Sized, mem::transmute}`.
- Local `macros` module via `#[macro_use]`.
- A wide set of sibling modules including `sse`, `fma`, `bmi1`, `bmi2`, `cpuid`, `fxsr`, `sha`, `rtm`, `f16c`, and others.
- `stdarch_test::assert_instr` only for the `ud2` test annotation.

## Integration Points
- This file is the central integration hub for the entire x86 intrinsic subsystem.
- Every listed source file in this work item is either re-exported here or depends on the vector types and helper traits defined here.
- Conditional re-exports like `#[cfg(not(stdarch_intel_sde))]` show that the module graph also adapts to build configuration.

## Risks
- Type layout compatibility is critical because many sibling modules transmute to and from these wrapper structs.
- A typo is visible in one unstable trait attribute string (`stdimd_internal` on `m128Ext`), which is a signal to review internal feature-annotation consistency before making changes.
- Because this file re-exports a large surface, edits can have broad downstream effects even when local code seems simple.

## Test/Build Signals
- The file includes `#[cfg(test)] mod test;` and re-exports test helpers, so type-level behavior is validated elsewhere in the x86 tree.
- `ud2()` has `assert_instr(ud2)`.
- The module list itself is a strong build signal: adding or removing a submodule here changes the public x86 intrinsic surface immediately.
