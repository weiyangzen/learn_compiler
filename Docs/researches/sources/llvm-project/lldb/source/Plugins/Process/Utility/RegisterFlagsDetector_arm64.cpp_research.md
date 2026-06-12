# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterFlagsDetector_arm64.cpp

## Purpose
This file implements ARM64 register-field detection using Linux/FreeBSD-compatible HWCAP bit definitions. It builds `RegisterFlags::Field` lists for core architectural and extension registers, then patches matching `RegisterInfo` entries.

## Important APIs/data structures
The file defines local HWCAP constants for FP16, DIT, SSBS, GCS, BTI, MTE, AFP, SME, EBF16, FPMR, POE, and MTE store-only. Detector functions return `Fields` vectors for `cpsr`, `fpsr`, `fpcr`, `mte_ctrl`, `svcr`, `fpmr`, GCS feature registers, and `por_el0`. Several static `FieldEnum` objects describe enumerated field values, such as FPCR rounding mode, MTE tag-check mode, FP8 formats, and POE permissions.

## Control flow
`DetectFields()` iterates over the fixed `m_registers` array and replaces each `RegisterFlags` field list with the detector output. Individual detector functions first check extension availability when needed and return an empty list if the register or extension is not present. `UpdateRegisterInfo()` builds a search list for registers with non-empty field lists, scans the caller's register table once, assigns `flags_type` for name matches, and erases matched names so the scan can exit early.

## Dependencies
It includes `RegisterFlagsDetector_arm64.h` and `lldb/lldb-private-types.h`. It deliberately defines HWCAP constants locally because the file is built on all systems.

## Integration points
This implementation complements `RegisterInfoPOSIX_arm64` optional extension registers. It adds field metadata after a target's capabilities are known, improving register display for status, floating-point, memory-tagging, SME, guarded-control-stack, and permission-overlay registers.

## Risks
Capability bits are manually mirrored from OS ABIs; stale values would produce wrong field visibility. `UpdateRegisterInfo()` matches by register name, so table naming changes can silently skip field attachment. Empty field lists are allowed for absent optional extensions and are not asserted.

## Test/build signals
Unit tests should feed synthetic HWCAP/HWCAP2/HWCAP3 masks and verify exact field names/ranges for each register. Regression tests should confirm absent extensions leave `flags_type` unset and that `UpdateRegisterInfo()` handles tables where optional registers are missing.
