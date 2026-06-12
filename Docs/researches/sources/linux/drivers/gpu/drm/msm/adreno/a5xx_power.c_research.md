# Research: sources/linux/drivers/gpu/drm/msm/adreno/a5xx_power.c

## Purpose

This file implements A5xx GPMU and power-management setup for A530/A540-class GPUs. It configures limits management, thermal/power payloads, SP/TP power collapse, GPMU firmware loading through the ringbuffer, and GPMU firmware BO construction from the catalog-provided firmware blob.

## Important APIs/Data Structures

- `a5xx_sequence_regs[]` contains A530-specific sequence register/value pairs for limits management.
- `_get_mvolts()` queries the OPP table for the voltage corresponding to a GPU frequency.
- `a530_lm_setup()` and `a540_lm_setup()` build AGC/GPMU limits-management configuration payloads.
- `a5xx_pc_init()` enables SP/TP power-collapse register settings.
- `a5xx_gpmu_init()` submits GPMU firmware through an indirect buffer, starts the GPMU, and checks firmware response registers.
- `a5xx_power_init()` is the exported high-level power setup function called by `a5xx_hw_init()`.
- `a5xx_gpmu_ucode_init()` parses the GPMU firmware blob and builds a GPU BO containing type4 packets to load GPMU instruction RAM.

## Control Flow

`a5xx_power_init()` returns immediately for A5xx chips without GPMU support. For A530 it runs `a530_lm_setup()`, for A540 it runs `a540_lm_setup()`, then it enables power collapse, starts the GPMU, and enables A530 limits management. `a5xx_gpmu_ucode_init()` runs earlier in main hardware init for A530/A540: it validates firmware size and ID, extracts command data, allocates a GPU-readable BO, emits packet4 register-load commands into it, records dword count, and releases the CPU mapping. Later `a5xx_gpmu_init()` submits that BO to CP with protected mode temporarily disabled and polls for a GPMU magic response.

## Dependencies

The file depends on `a5xx_gpu.h`, PM OPP APIs, GEM BO allocation/mapping helpers, A5xx GPMU register definitions, ringbuffer packet macros, and firmware blobs referenced as `ADRENO_FW_GPMU` in the catalog.

## Integration Points

`a5xx_gpu.c` calls `a5xx_gpmu_ucode_init()` during hardware init before programming GPMU instruction base behavior, and `a5xx_power_init()` after ME initialization. Catalog entries decide whether GPMU firmware exists. Runtime PM resume/suspend in `a5xx_gpu.c` interacts with the power-collapse domains configured here.

## Risks

Power setup is limited to A530/A540 and silently returns for other chips. Firmware parsing is conservative but failure often just returns without GPMU setup, reducing power features rather than failing probe. Several power and thermal constants are hard-coded, including thresholds and payload sizes. `_get_mvolts()` can return zero if the OPP lookup fails, which would be written into the payload. GPMU timeout logs errors but is treated as nonfatal in `a5xx_gpmu_init()`, so degraded power behavior may only appear in logs.

## Test/Build Signals

Build requires PM OPP support and A5xx register definitions. Runtime signals include valid GPMU firmware BO named `gpmufw`, successful `BABEFACE` response in `REG_A5XX_GPMU_GENERAL_0`, no GPMU initialization failure value in `GENERAL_1` for non-A530, and stable suspend/resume/power-collapse behavior. Validation should include both A530 and A540 because their LM setup payloads differ.
