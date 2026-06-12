# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterFlagsDetector_arm64.h

## Purpose
This header declares `Arm64RegisterFlagsDetector`, a helper that detects bitfield descriptions for ARM64 status/control registers based on hardware capabilities. It lets LLDB attach accurate `RegisterFlags` metadata for live processes and core files where the same register may expose different fields on different CPUs.

## Important APIs/data structures
`DetectFields(uint64_t hwcap, uint64_t hwcap2, uint64_t hwcap3)` computes fields from capability masks. `UpdateRegisterInfo(const RegisterInfo *, uint32_t)` attaches detected flags to matching `RegisterInfo` entries. `HasDetected()` reports whether detection has run. Private `RegisterEntry` stores a register name, a `RegisterFlags` object, and a detector function. The tracked registers are `cpsr`, `fpsr`, `fpcr`, `mte_ctrl`, `svcr`, `fpmr`, `gcs_features_enabled`, `gcs_features_locked`, and `por_el0`.

## Control flow
Expected use is long-lived instance creation, capability collection, `DetectFields()`, then `UpdateRegisterInfo()`. The header documents the ordering and lifetime requirements: register infos will point into the detector instance's `RegisterFlags` storage.

## Dependencies
It depends on `lldb/Target/RegisterFlags.h`, LLVM `StringRef`, and `std::function`. It forward-declares `RegisterInfo`.

## Integration points
ARM64 POSIX/native process code can use this detector after building register-info tables, especially when optional register sets such as MTE, SME, FPMR, GCS, and POE are present. Core-file readers can derive the same metadata from note-provided HWCAP values.

## Risks
Calling `UpdateRegisterInfo()` before `DetectFields()` is invalid and asserted in the implementation. Because pointers into the detector are stored in `RegisterInfo`, detector lifetime must cover all register-info use. Concurrent detection/update requires external synchronization.

## Test/build signals
Tests should exercise all capability combinations that add or suppress fields and verify `flags_type` is attached only after detection. Build signals include compatibility with the `RegisterFlags` API and all named ARM64 extension registers.
