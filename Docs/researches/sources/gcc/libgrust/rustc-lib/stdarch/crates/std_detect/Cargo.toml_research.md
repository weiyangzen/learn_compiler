# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/Cargo.toml

## Purpose
This manifest defines the `std_detect` crate, which provides Rust’s runtime CPU-feature detection support used by `stdarch` and related consumers.

## Important APIs/Data Structures
Important manifest declarations include package metadata, optional `libc` support, `cfg-if`, and feature flags `std_detect_dlsym_getauxval`, `std_detect_file_io`, and `std_detect_env_override`. Dev-dependencies `auxv` and `cupid` indicate testing or development support for auxiliary-vector and CPUID-oriented scenarios.

## Control Flow
At the manifest level, control flow is feature selection: default builds enable file I/O and `dlsym(getauxval)` support, while `std_detect_env_override` adds an environment-based override path that is consumed by `detect/cache.rs`.

## Dependencies
The crate depends on `cfg-if` unconditionally and on `libc` only when the `std_detect_dlsym_getauxval` feature is enabled. Dev builds add `auxv` and `cupid`.

## Integration Points
This manifest is the packaging boundary for all files under `src/detect`. Its feature flags directly influence cache initialization and OS-detection backends. The crate is also consumed by tests such as `core_arch/tests/cpu-detection.rs`.

## Risks
Because behavior changes substantially with feature flags, configuration drift across build environments is a real risk. Optional `libc` and OS-probing features make portability a build-time concern rather than a purely runtime one.

## Test/Build Signals
Default features are explicitly declared, which is a strong build signal for the expected production configuration. The presence of dev-dependencies for CPU/auxv probing suggests the crate is tested against real platform-detection mechanisms rather than only mocked logic.
