# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_arm64_sve.h

## Purpose
This header emits the AArch64 SVE-capable `RegisterInfo` table. It extends the base ARM64 table with SVE VG, Z, P, and FFR registers while redefining vector/pseudo-register relationships so base v/s/d registers are aliases of scalable Z registers.

## Important APIs/data structures
The SVE enum starts `sve_vg` at `exc_far`, then assigns z0-z31, p0-p15, and ffr. The header requires `SVE_OFFSET_VG` and the base macros from `RegisterInfos_arm64.h`. It defines invalidation arrays connecting s/d/v pseudo registers to their owning z registers, containment arrays for z registers, and macros `DEFINE_VREG_SVE`, `DEFINE_FPU_PSEUDO_SVE`, `DEFINE_ZREG`, and `DEFINE_PREG`. The emitted `g_register_infos_arm64_sve_le` table includes base GPRs, scalable-aware FPU aliases, `vg`, all Z registers, all predicate registers, and FFR.

## Control flow
The header is macro-expanded only when `DECLARE_REGISTER_INFOS_ARM64_STRUCT` is set. Initial Z and V register sizes/offsets are placeholders; `RegisterInfoPOSIX_arm64::ConfigureVectorLengthSVE()` rewrites sizes and offsets at runtime according to vector length.

## Dependencies
It depends on definitions from `RegisterInfos_arm64.h`, the including `.cpp`'s `SVE_OFFSET_VG`, and LLDB register metadata types. It does not stand alone.

## Integration points
`RegisterInfoPOSIX_arm64.cpp` uses this table when SVE or streaming SVE is present. The table provides the metadata that native Linux SVE regset handling resizes dynamically.

## Risks
The enum's reuse of `exc_far` as the SVE start is non-obvious and must match ARM64 POSIX range logic. Placeholder offsets/sizes are invalid until configured for actual vector length. Alias invalidation expands substantially under SVE, so stale metadata can cause inconsistent Z/V/S/D views.

## Test/build signals
Tests should validate table count through `sve_ffr + 1`, runtime resizing for several VQ values, predicate/FFR size calculation as VQ*16/8, and cache invalidation among Z, V, S, and D aliases.
