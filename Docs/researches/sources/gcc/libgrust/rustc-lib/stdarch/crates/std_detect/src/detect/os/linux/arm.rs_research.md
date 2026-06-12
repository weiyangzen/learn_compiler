# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/os/linux/arm.rs

## Purpose
This file implements Linux ARM runtime feature detection, using auxv when available and `/proc/cpuinfo` as a fallback, with extra handling for known broken NEON hardware.

## Important APIs/Data Structures
- `detect_features() -> cache::Initializer`.
- `has_broken_neon(cpuinfo: &CpuInfo) -> bool`.
- `Feature::{neon, pmull, crc, crypto}`.

## Control Flow
The detector initializes an empty cache and first checks Linux auxv bits: `hwcap` bit 12 for NEON and `hwcap2` bits for PMULL, CRC, and the AES/PMULL/SHA1/SHA2 crypto bundle. If auxv is unavailable, it parses `/proc/cpuinfo` fields instead. In the fallback path, NEON is additionally rejected for a specific Qualcomm Krait signature identified by `has_broken_neon`.

## Dependencies
- `super::{auxvec, cpuinfo}`.
- `crate::detect::{bit, cache, Feature}`.

## Integration Points
The Linux dispatcher selects this module for `target_arch = "arm"`. The broken-NEON heuristic protects higher-level optimized code from relying on faulty hardware despite nominal feature strings.

## Risks
- The `/proc/cpuinfo` path depends on exact field spelling and formatting.
- The Krait blacklist is a targeted workaround; other problematic CPUs would still be accepted.
- Detection coverage is narrower than AArch64 and limited to four modeled features.

## Test/Build Signals
ARM-specific tests in `cpu-detection.rs` exercise the macro surface, and Linux auxv fixtures include an ARM RPi3 sample that validates the raw parser.
