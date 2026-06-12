# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/lib.rs

## Purpose
This is the crate root for `std_detect`, the standard-library-oriented runtime CPU feature detection crate. It sets unstable/nightly build configuration, chooses `std` versus `core` imports, and exposes the hidden `detect` module.

## Important APIs/Data Structures
- Crate-level feature gates: `const_fn`, `staged_api`, `stdsimd`, `doc_cfg`, `allow_internal_unstable`.
- Conditional imports of `std::{arch, env, fs, io, mem, sync}` or `core::{arch, mem, sync}`.
- Optional `extern crate libc` behind `std_detect_dlsym_getauxval`.
- `pub mod detect`.

## Control Flow
At compile time, `cfg_if!` decides whether the crate can rely on `std`-based file I/O or environment overrides. That controls both imported modules and whether auxiliary-vector readers may open procfs files. The rest of the file is setup: unstable attributes, no-std configuration, target-specific feature gating, and public exposure of `detect`.

## Dependencies
- `cfg_if`.
- Optional `libc`.
- Standard or core library modules depending on features.

## Integration Points
Every runtime detector module relies on the imports and feature gates established here. Downstream crates use the public macros and `detect` module exported from this crate root.

## Risks
- Build behavior changes materially with cargo features such as `std_detect_file_io`, `std_detect_env_override`, and `std_detect_dlsym_getauxval`.
- Nightly-only feature gates make this crate tightly coupled to compiler capabilities.

## Test/Build Signals
Target-specific crate attributes show where extra compiler support is required, especially Linux linkage and FreeBSD AArch64 `llvm_asm`. The test suite under `crates/std_detect/tests` exercises the public surface exported from this root.
