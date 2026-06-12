# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfoPOSIX_arm64.cpp

## Purpose
This file implements AArch64 POSIX register metadata, including dynamic extension register sets and SVE/SME vector-length-dependent sizing. It is the central ARM64 register-info implementation for LLDB's POSIX process utility layer.

## Important APIs/data structures
Offset macros define GPR/FPU/SVE/exception/debug layout positions. Including `RegisterInfos_arm64.h` and `RegisterInfos_arm64_sve.h` emits base and SVE register tables. Static extension arrays define PAuth, MTE, TLS, SME/SME2, FPMR, GCS, and POE registers. Register-set arrays define base GPR/FPU/SVE sets and optional set templates. Dynamic vectors store appended `RegisterInfo` and `RegisterSet` records.

## Control flow
The constructor accepts `aarch64` and `aarch64_32`, initializes base GPR/FPU set ranges, selects the SVE table when SVE or SSVE is present, and copies static tables into dynamic storage when optional dynamic sets are requested. `AddRegSet*()` methods append registers, compute byte offsets from the previous entry, assign LLDB register numbers, update per-set ranges, and point set register arrays at backing collections. `ConfigureVectorLengthSVE()` validates the requested vector quadword count, prevents disabling SVE once enabled, builds/caches resized register-info tables, updates FPSR/FPCR/VG/Z/P/FFR offsets and sizes, and switches `m_register_info_p`. `ConfigureVectorLengthZA()` updates the dynamic ZA register size to `(vq * 16)^2`.

## Dependencies
It depends on `RegisterInfoPOSIX_arm64.h`, LLDB defines, LLVM compiler helpers, and the ARM64 base/SVE register-info headers. It uses LLVM algorithms such as `llvm::copy` and `llvm::is_contained`.

## Integration points
Native ARM64 contexts use this class to decide available register sets, read offsets for optional blocks, and classify registers. The SVE/SME support integrates with Linux regsets where vector lengths can change during execution. `AddRegSetSME()` also wires SVE `vg` invalidation to streaming `svg`.

## Risks
Dynamic register offsets are derived from the previous table entry, so a wrong base table order cascades into every optional set. `ConfigureVectorLengthZA()` mutates through a `const_cast`, relying on active storage being mutable dynamic data. `GetRegNumSMESVG()` and offset getters assume the corresponding optional set was added. The SVE enum starts at an exception register number in the SVE header, which makes range logic sensitive.

## Test/build signals
Static assertions validate register-set array lengths. Runtime tests should exercise base-only, SVE, SSVE/SME, and each optional extension mask; verify dynamic offsets are monotonic; check SVE sizes for several VQ values; and ensure invalid vector sizes leave existing configuration unchanged.
