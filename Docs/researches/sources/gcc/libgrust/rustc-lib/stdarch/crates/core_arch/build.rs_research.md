# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/build.rs

## Purpose
Emits Cargo cfg flags used by `core_arch` documentation and by tests that need to know when all SIMD intrinsics should be considered available.

## Important APIs/data structures
- Cargo directives:
  - `cargo:rustc-cfg=core_arch_docs`
  - `cargo:rerun-if-env-changed=RUSTFLAGS`
  - conditional `cargo:rustc-cfg=all_simd`
- Environment read of `RUSTFLAGS`

## Control flow
The script always enables `core_arch_docs`, asks Cargo to rerun when `RUSTFLAGS` changes, and conditionally enables `all_simd` if `RUSTFLAGS` contains `unimplemented-simd128`.

## Dependencies
- Depends on Cargo build-script env conventions.
- Semantically depends on downstream code checking these cfgs.

## Integration points
- `core_arch_docs` is consumed by documentation builds and doc-specific cfg paths.
- `all_simd` informs intrinsic tests that otherwise gated wasm SIMD operations should be treated as available.

## Risks
- String-matching `RUSTFLAGS` is simple but brittle.
- Build behavior changes if flag spelling or injection method changes.

## Test/build signals
- Build-time only; the produced cfgs alter compilation and test coverage shape.
