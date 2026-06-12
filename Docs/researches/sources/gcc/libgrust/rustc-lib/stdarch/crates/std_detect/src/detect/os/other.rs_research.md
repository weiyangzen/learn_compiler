# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/os/other.rs

## Purpose
This module is the safe fallback runtime detector for unsupported operating systems and for Miri. It reports no additional runtime features.

## Important APIs/Data Structures
- `detect_features() -> cache::Initializer`.

## Control Flow
The function simply returns `cache::Initializer::default()`, leaving every runtime-detectable feature bit unset.

## Dependencies
- `crate::detect::cache`.

## Integration Points
`detect/mod.rs` routes Miri and all unsupported OS/architecture combinations here. This keeps feature-detection macros functional while ensuring they never claim unsupported runtime capabilities.

## Risks
- Consumers may misinterpret “all false” as a real hardware limitation rather than a platform-support limitation.
- Unsupported platforms do not get any observability beyond the absence of features.

## Test/Build Signals
This file is the explicit fallback path documented in `detect/mod.rs`, which makes it part of the intended build behavior rather than dead code.
