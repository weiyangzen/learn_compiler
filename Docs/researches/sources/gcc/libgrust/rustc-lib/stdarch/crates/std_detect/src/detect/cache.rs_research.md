# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/cache.rs

## Purpose
This file implements the one-time cache for runtime CPU-feature detection results so repeated feature queries avoid repeated OS or CPUID probing.

## Important APIs/Data Structures
Core items are `Initializer(u64)`, `Cache(AtomicUsize)`, the static `CACHE: [Cache; 2]`, and the public internal entry point `pub(crate) fn test(bit: u32) -> bool`. Helper functions `set_bit`, `test_bit`, and `unset_bit` manipulate the packed bitset. `Cache` uses one high bit as an initialization sentinel and stores the remaining bits as feature state.

## Control Flow
`test(bit)` maps the requested global bit index into one of two cache slots, tries a relaxed atomic load via `Cache::test`, and falls back to `detect_and_initialize()` on the first miss. `detect_and_initialize()` calls `initialize(super::os::detect_features())`; when the `std_detect_env_override` feature is enabled, `initialize` also parses `RUST_STD_DETECT_UNSTABLE` and unsets named features before writing the cache. `do_initialize` splits the `u64` initializer across the two cache words.

## Dependencies
The file depends on `crate::sync::atomic::{AtomicUsize, Ordering}` and on `super::os::detect_features()`. With `std_detect_env_override`, it additionally depends on `crate::env::var` and `super::Feature::from_str`.

## Integration Points
This is the core runtime memoization layer behind the generated `__is_feature_detected` predicates from `detect/macros.rs`. Any architecture declaration that expands through `features!` eventually relies on this file for efficient repeated lookups.

## Risks
The bit-packing scheme is dense and subtly constrained by `CACHE_CAPACITY`, `Cache::CAPACITY`, and the sentinel bit. Off-by-one mistakes here would silently corrupt feature state. The file intentionally uses `Relaxed` atomics, so correctness depends on the claim that only modification order for a single location matters. Environment overrides can also make observed runtime features differ from actual hardware support.

## Test/Build Signals
There are no local unit tests in the file, so confidence comes from extensive downstream use. Comments are unusually detailed about cache semantics, initialization strategy, and the rationale for relaxed atomics, which is a strong maintenance signal for future changes.
