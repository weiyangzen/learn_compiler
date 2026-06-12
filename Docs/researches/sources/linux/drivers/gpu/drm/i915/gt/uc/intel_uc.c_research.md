# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_uc.c

## Purpose

This file orchestrates the unified i915 microcontroller lifecycle for GuC, HuC, and GSC uC components. It expands default module options, fetches firmware, initializes software and hardware state, loads firmware into WOPCM, enables GuC communication/submission/SLPC, handles reset and suspend/resume flows, and tears down uC resources.

## Important APIs/Data Structures

Public functions include `intel_uc_init_early`, `intel_uc_init_late`, `intel_uc_driver_late_release`, `intel_uc_driver_remove`, `intel_uc_init_mmio`, reset prepare/reset/finish/cancel hooks, suspend/runtime suspend hooks, and resume/runtime resume hooks.

The file selects between `uc_ops_on` and `uc_ops_off`, implementing the function table declared in `intel_uc.h`. Important state includes `struct intel_uc` members `guc`, `huc`, `gsc`, `load_err_log`, `reset_in_progress`, and `fw_table_invalid`. Hardware setup centers on WOPCM registers `GUC_WOPCM_SIZE` and `DMA_GUC_WOPCM_OFFSET`, GuC CT communication, and firmware load status.

## Control Flow

Early init expands `enable_guc=-1` defaults based on platform generation, initializes GuC/HuC/GSC early state, confirms options, and installs on/off ops. Firmware fetch loads GuC first; HuC and GSC are disabled if GuC fetch fails because their flows depend on GuC/uC setup.

Hardware init prints selected firmware versions, validates loadability and locked WOPCM state, programs WOPCM, resets interrupts, applies Gen9 retry policy, temporarily relaxes power limits/raises RPS, sanitizes GuC before each load attempt, uploads HuC, resets ADS, writes GuC params, uploads GuC, enables CT communication, authenticates or refreshes HuC status, enables GuC submission, and optionally enables SLPC. Error paths capture GuC logs, restore RPS/power, sanitize, and return `-EIO` while preserving display/KMS where possible.

Reset prepare disables submission and sanitizes firmware; reset replays GuC submission state; reset finish re-enables GuC submission. Suspend paths flush GSC and GuC work, wake TLB waiters, optionally send GuC suspend, and disable CT during runtime suspend. Resume paths restore firmware mappings, re-enable communication when required, resume GuC/GSC, re-enable SLPC interrupts as needed, and invalidate GuC/engine TLBs.

## Dependencies

The file depends on GT print/reset/RPS helpers, GuC/GSC/HuC core and firmware helpers, GuC ADS/submission/SLPC/RC, runtime PM, uncore register access, hardware monitor power-limit helpers, and i915 parameters.

## Integration Points

Driver probe and GT lifecycle code call this file through the inline wrappers in `intel_uc.h`. GuC submission, HuC firmware/auth, GSC uC loading, SLPC power management, and debug/error handling all depend on this orchestration. Runtime PM and system suspend/resume paths enter through these hooks.

## Risks

The fallback policy is intentionally conservative: once hardware was configured for GuC, continuing without it can hang the GPU. WOPCM programming is one-way until reset and must match partitioning. Firmware load order matters because older HuC auth uses GuC. Error paths must restore RPS/power state, preserve load error logs, and avoid CT communication mismatches. Runtime suspend must wait for outstanding G2H messages before disabling CT.

## Test/Build Signals

Signals include `enable_guc` option logs, firmware version logs, WOPCM programming errors, GuC load retry logs, captured load error logs, GuC communication enable/disable logs, submission/SLPC enabled logs, suspend/resume diagnostics, and reset warnings for unexpected outstanding G2H messages.
