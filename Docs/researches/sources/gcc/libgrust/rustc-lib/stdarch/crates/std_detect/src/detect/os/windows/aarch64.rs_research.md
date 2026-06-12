# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/os/windows/aarch64.rs

## Purpose
This backend implements Windows AArch64 runtime feature detection through the OS API `IsProcessorFeaturePresent`.

## Important APIs/Data Structures
- `detect_features() -> cache::Initializer`.
- FFI binding for `IsProcessorFeaturePresent`.
- Windows constants `PF_ARM_NEON_INSTRUCTIONS_AVAILABLE`, `PF_ARM_V8_CRYPTO_INSTRUCTIONS_AVAILABLE`, and `PF_ARM_V8_CRC32_INSTRUCTIONS_AVAILABLE`.

## Control Flow
The detector declares the needed Windows constants and FFI signature, then uses unsafe calls to populate a `cache::Initializer`. It maps NEON availability to `Feature::asimd`, CRC32 to `Feature::crc`, and the combined crypto flag to both `Feature::crypto` and `Feature::pmull`. Features that Windows does not expose, such as `fp`, are intentionally left unset.

## Dependencies
- `crate::detect::{cache, Feature}`.
- Native Windows system API.

## Integration Points
`detect/mod.rs` selects this file only for `target_os = "windows"` and `target_arch = "aarch64"`. Its conservative output lets cross-platform AArch64 feature checks share the same macro surface.

## Risks
- Windows exposes a much coarser feature model than Linux or direct-register probing.
- The code relies on undocumented or under-documented AArch64 constants mentioned in comments.

## Test/Build Signals
There are no local tests, so this backend depends on platform build success and any downstream runtime macro checks on Windows AArch64 hosts.
