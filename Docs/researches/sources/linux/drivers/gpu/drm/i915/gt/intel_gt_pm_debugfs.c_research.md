# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_pm_debugfs.c

## Purpose
This file implements GT PM debugfs files for forcewake state, RC/DRPC status, frequency reporting, LLC tables, RPS boost state, and performance limit reasons.

## Important APIs/data structures
Exports are `intel_gt_pm_debugfs_register`, `intel_gt_pm_frequency_dump`, `intel_gt_pm_debugfs_forcewake_user_open`, and `intel_gt_pm_debugfs_forcewake_user_release`. It uses seq files, `drm_printer`, `gt->user_wakeref`, uncore forcewake domains, `gt->rc6`, `gt->rps`, and perf-limit registers selected by `intel_gt_perf_limit_reasons_reg()`.

## Control flow
Opening `forcewake_user` increments a user wakeref, grabs GT PM, and optionally grabs user forcewake; release reverses that. DRPC show chooses platform-specific dump logic for MTL, VLV/CHV, Gen6+, or ILK. Frequency dump chooses Gen5, VLV/CHV, Gen6+, or no-info paths. Conditional registration exposes LLC only when LLC exists, RPS boost only without GuC SLPC and with RPS, and perf-limit reasons only when the register is valid.

## Dependencies
It depends on GT debugfs/PM/clock/register headers, RC6/RPS/LLC, uncore, runtime PM, pcode, IOSF sideband, and register definitions.

## Integration points
Core GT debugfs registration calls this file. Upper-level non-GT debugfs code can use the forcewake open/release helpers.

## Risks
Debugfs readers touch live hardware registers and must hold runtime PM/forcewake where needed. `forcewake_user` can intentionally keep hardware awake, so open/release imbalance affects power. Perf-limit clear only clears log bits and must not write status bits.

## Test/build signals
Build coverage validates debugfs and register helpers. Runtime signals include readable PM debugfs files, accurate conditional file presence, and no forcewake leaks after closing `forcewake_user`.
