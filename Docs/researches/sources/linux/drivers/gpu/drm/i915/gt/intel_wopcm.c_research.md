# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_wopcm.c

## Purpose
`intel_wopcm.c` computes and validates the Write Once Protected Content Memory layout used by GuC and HuC firmware, GuC stack/reserved regions, and hardware context reservations.

## Important APIs/data structures
- `intel_wopcm_init_early()` sets the total WOPCM size for GT UC-capable platforms.
- `intel_wopcm_init()` computes or reads the GuC WOPCM base/size and stores valid values in `wopcm->guc`.
- Internal validation helpers include `context_reserved_size()`, `gen9_check_dword_gap()`, `gen9_check_huc_fw_fits()`, `check_hw_restrictions()`, and `__check_layout()`.
- Register helpers include `__wopcm_regs_locked()` and `__wopcm_regs_writable()`.

## Control flow
Early init exits when GT UC is unsupported, otherwise selects 2 MiB WOPCM for Gen11+ or 1 MiB for earlier Gen9-era platforms. Full init reads GuC/HuC firmware upload sizes, exits if GuC firmware is absent, asserts basic size invariants, then checks whether GuC WOPCM registers are already locked. If locked, it trusts the programmed base/size, with a maximum-size validation adjustment when i915 cannot write the registers due to GuC deprivilege.

If registers are not locked, the code rejects unlocked registers when a media GT exists, computes `guc_wopcm_base` after HuC firmware plus the reserved WOPCM area, aligns it to the GuC WOPCM offset alignment, clamps it below context-reserved space, assigns the remaining aligned space to GuC, and validates the whole layout. Valid layouts populate `wopcm->guc.base` and `wopcm->guc.size`.

## Dependencies
The file depends on DRM logging, `intel_wopcm.h`, `i915_drv.h`, GT/UC state available through `struct intel_gt`, firmware upload-size helpers, uncore MMIO reads, GuC/HuC support helpers, platform macros, and WOPCM register definitions.

## Integration points
The computed layout is later used by GuC WOPCM register programming and GuC/HuC firmware upload. It integrates with GT UC detection, GuC deprivilege restrictions, media GT handling, and hardware context reservation rules for BXT, ICL, and Gen9+ platforms.

## Risks
WOPCM registers are write-once, so incorrect layout computation or trusting invalid prelocked firmware values can prevent GuC/HuC upload. Gen9 has extra hardware restrictions: a dword gap requirement and HuC firmware fit requirement. Media GT platforms are assumed to have prelocked WOPCM registers; unlocked registers with a media GT are treated as an error. Size calculations must account for reserved bottom, GuC reserved/stack/FW space, HuC firmware, and top hardware context reservations.

## Test/build signals
There is no direct selftest include. Runtime validation emits `drm_err` for invalid layouts and `drm_dbg` for selected or prelocked regions. `GEM_BUG_ON` checks catch impossible size and double-initialization conditions.
