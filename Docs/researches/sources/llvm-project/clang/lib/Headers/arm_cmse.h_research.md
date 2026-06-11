# Research: sources/llvm-project/clang/lib/Headers/arm_cmse.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/arm_cmse.h`
- Purpose: exposes Arm CMSE helpers for TrustZone memory-region introspection, address-range validation, and non-secure function-pointer handling.
- Symbols/configuration: active only when `__ARM_FEATURE_CMSE & 0x1`; defines permission flags (`CMSE_MPU_*`, `CMSE_AU_NONSECURE`, `CMSE_NONSECURE`), `cmse_address_info_t`, TT/TTT/TTA/TTAT wrappers, `cmse_check_address_range`, and secure-mode helpers like `cmse_nonsecure_caller`.
- Dependencies/integration: depends on `<stddef.h>`/`<stdint.h>` and CMSE builtins such as `__builtin_arm_cmse_TT`; the union bitfield layout is endianness-sensitive and part of the observable interface.
- Risks/study notes: `cmse_check_address_range` is the main logic-heavy function here; it guards wraparound, enforces 32-byte TT granularity, rejects region-boundary crossings, and conditionally denies unsupported flag combinations.
