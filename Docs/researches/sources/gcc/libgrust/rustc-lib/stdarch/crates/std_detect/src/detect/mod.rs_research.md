# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/mod.rs

## Purpose
This is the runtime feature-detection hub for `std_detect`. It selects the architecture-specific feature enum and macro layer, selects the OS-specific backend, and exposes the `features()` iterator used by tests and consumers of the unstable detection API.

## Important APIs/Data Structures
- `Feature`: architecture-specific enum imported from `detect/arch/*`.
- `__is_feature_detected`: hidden macro support module re-exported for downstream macro expansion.
- `check_for(x: Feature) -> bool`: thin wrapper over the shared cache.
- `features() -> impl Iterator<Item = (&'static str, bool)>`: enumerates feature names and their cached enabled state.

## Control Flow
`cfg_if!` first chooses the active `arch` module, falling back to a stub `Feature::Null` implementation on unsupported targets. A second `cfg_if!` chooses the runtime OS backend: `x86` is OS-independent, Linux/FreeBSD/Windows AArch64 use dedicated modules, Miri and unsupported cases use `os/other.rs`. `check_for` consults `cache::test`, so actual probing happens lazily through the cache initializer in the selected backend. `features()` walks `0..Feature::_last`, transmutes each discriminant to `Feature`, converts it to a name, and queries the cache.

## Dependencies
- `cfg_if` for target-dependent module selection.
- Internal `bit` and `cache` helpers.
- Architecture modules under `detect/arch/*`.
- OS backends under `detect/os/*`.
- `crate::mem::transmute` for feature enumeration.

## Integration Points
Public `is_*_feature_detected!` macros expand into the hidden `__is_feature_detected` re-export and eventually into `check_for`. The selected OS backend must provide a compatible `check_for` path, typically via the cache initializer macros generated in arch modules. `features()` is used by detection tests to dump or inspect the full feature set.

## Risks
- Feature iteration depends on enum layout and `_last` sentinel correctness.
- Unsupported targets silently degrade to no features, which is safe but can hide missing implementations.
- Wrong `cfg` routing would connect macros to the wrong backend.

## Test/Build Signals
`#![unstable(feature = "stdsimd")]` and target-feature gating in the crate root show this code is nightly-only infrastructure. The `std_detect/tests/cpu-detection.rs` test exercises `features()` and macro entry points across architectures.
