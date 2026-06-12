# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_freq.c

## Purpose
`xe_gt_freq.c` implements the per-GT raw frequency sysfs interface backed by GuC SLPC/PC state. It exposes actual, current, RP level, min/max, and power profile controls under `freq0`.

## Important APIs and Data Structures
The exported API is `xe_gt_freq_init`. Sysfs attributes include read-only `act_freq`, `cur_freq`, `rp0_freq`, `rpa_freq`, `rpe_freq`, `rpn_freq`, and read-write `min_freq`, `max_freq`, `power_profile`. The implementation maps the sysfs kobject back to `struct xe_guc_pc`.

## Control Flow
Initialization skips devices with `skip_guc_pc`, creates `freq0` under the GT sysfs node, installs frequency attributes, registers managed cleanup, and initializes throttling. Read paths take runtime PM when the GuC PC query needs live hardware. Store paths parse numbers or profile strings, take runtime PM, and call GuC PC setters.

## Dependencies
This file depends on sysfs/kobject APIs, DRM managed cleanup, GT sysfs mapping, GT types, GuC PC frequency/profile functions, GT throttling initialization, and runtime PM guards.

## Integration Points
`xe_gt.c` calls `xe_gt_freq_init` after GT sysfs and idle setup and before full hardware initialization. `xe_gt_sanitize_freq` in `xe_gt.c` restores stashed GuC PC frequencies after GSC load or reset-related WAs.

## Risks
Frequency controls are direct user-facing sysfs ABI; unit and error behavior must remain stable. Runtime PM is required for live queries and setters. Devices without GuC PC intentionally do not expose the directory. Min/max setters delegate policy validation to GuC PC, so user-visible errors come from that layer.

## Test and Build Signals
Runtime validation includes `freq0` presence when GuC PC is enabled, correct readable RP values, successful min/max writes, power profile string handling, and clean removal through managed cleanup. Suspend/resume tests should verify no sysfs reads deadlock runtime PM.
