# Research: sources/linux/drivers/gpu/drm/msm/adreno/a5xx_catalog.c

## Purpose

This file declares the supported Adreno A5xx catalog entries. It maps A505, A506, A508, A509, A510, A512, A530, and A540 chip IDs to firmware names, GMEM sizes, inactive periods, quirks, zap shader firmware, and the A5xx function table.

## Important APIs/Data Structures

- `static const struct adreno_info a5xx_gpus[]` is the generation match table.
- Entries define `.family = ADRENO_5XX`, `.revn`, PM4/PFP/GPMU firmware slots, `.gmem`, `.inactive_period`, `.quirks`, `.funcs`, and optional `.zapfw`.
- Quirk flags include `ADRENO_QUIRK_TWO_PASS_USE_WFI`, `ADRENO_QUIRK_LMLOADKILL_DISABLE`, and `ADRENO_QUIRK_FAULT_DETECT_MASK`.
- `DECLARE_ADRENO_GPULIST(a5xx)` publishes the list to shared Adreno matching.

## Control Flow

The file is static catalog data. During probe, common Adreno code chooses an entry by chip ID and supplies the metadata to `a5xx_gpu_init()`, firmware loading, hardware initialization, and helper predicates such as `adreno_is_a530()` and `adreno_is_a540()`.

## Dependencies

The file depends on `adreno_gpu.h` for the catalog types/macros and on `a5xx_gpu.h` for `a5xx_gpu_funcs`.

## Integration Points

Firmware names feed PM4/PFP/GPMU allocation in `a5xx_ucode_load()` and `a5xx_gpmu_ucode_init()`. Zap shader names are consumed by secure-mode initialization in `a5xx_hw_init()`. Quirks influence hardware workarounds in `a5xx_hw_init()`, including two-pass WFI, local-memory load-kill disable, and hang-detection masking. Inactive period values tune runtime PM behavior for several lower A5xx chips.

## Risks

Wrong quirk selection can cause subtle rendering faults, false hang detection, or missing workarounds. A530/A540 entries include GPMU firmware while smaller A5xx entries generally do not; mismatches can break power management. Zap shader firmware names vary and are security-path sensitive. Several devices share PM4/PFP firmware, so compatibility is centralized in this table.

## Test/Build Signals

Build success validates catalog macro and function-table references. Runtime signals include correct chip matching, successful PM4/PFP and optional GPMU/zap firmware loading, expected inactive-period behavior, and absence of workaround-related faults. Hardware coverage should include at least one lower A50x/A51x GPU and one A530/A540 GPU because their power and firmware paths diverge.
