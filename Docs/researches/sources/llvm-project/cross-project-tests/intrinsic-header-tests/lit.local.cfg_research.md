# Research: sources/llvm-project/cross-project-tests/intrinsic-header-tests/lit.local.cfg

## Purpose

`intrinsic-header-tests/lit.local.cfg` disables intrinsic-header tests when clang is not available in the configured test environment.

## Important APIs/Data Structures

- `config.available_features` is checked for `clang`.
- `config.unsupported` is set when that feature is absent.

## Control Flow

Lit executes the file during discovery. The directory remains enabled only if parent configuration has successfully made clang available.

## Dependencies

It depends on parent cross-project lit configuration adding the `clang` feature through `llvm_config.use_clang`. Individual tests add target-specific `REQUIRES` lines.

## Integration Points

The gate applies to tests such as `wasm_simd128.c`, which need clang to compile intrinsic headers to assembly for FileCheck.

## Risks

The gate does not check target support, feature flags, or headers; those remain per-test responsibilities. A missing `clang` feature skips all coverage in the directory.

## Test/Build Signals

A non-clang configuration should skip the directory. With clang available, lit should collect C tests and let their own requirements determine execution.
