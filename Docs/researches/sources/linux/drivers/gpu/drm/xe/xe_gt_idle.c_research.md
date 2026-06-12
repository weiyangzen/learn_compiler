# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_idle.c

## Purpose
`xe_gt_idle.c` manages GT idle and power-gating state, exposes idle sysfs files, prints power-gating diagnostics, tracks residency counter wraparound, and provides RC6/C6 enable and disable helpers.

## Important APIs and Data Structures
Public APIs are `xe_gt_idle_init`, `xe_gt_idle_enable_pg`, `xe_gt_idle_disable_pg`, `xe_gt_idle_pg_print`, `xe_gt_idle_residency_msec`, `xe_gt_idle_enable_c6`, and `xe_gt_idle_disable_c6`. The main state is `struct xe_gt_idle`, with name, `powergate_enable`, residency multiplier, extended residency counters, raw spinlock, and GuC PC callback pointers.

## Control Flow
Initialization skips SR-IOV VFs, creates `gtidle` sysfs, initializes the lock, names the state as render or media C-state, assigns GuC PC residency/status callbacks, creates sysfs files, enables power gating, and registers cleanup. Power-gating enable computes render/media/sampler/video-domain bits from GT type, engine masks, media version, platform, and workarounds, then writes `POWERGATE_ENABLE` under forcewake. Residency reads take a raw spinlock, extend a wrapping 32-bit hardware counter into a driver-side 64-bit accumulated value, and convert to milliseconds.

## Dependencies
This file depends on DRM managed cleanup, generated WA metadata, forcewake, device/GT helpers, GT sysfs mapping, GuC PC idle/residency callbacks, GT registers, MMIO, runtime PM, SR-IOV detection, and workaround checks.

## Integration Points
`xe_gt.c` initializes idle sysfs during GT init, disables power gating during suspend/runtime suspend, and reenables it during resume. GT debugfs uses `xe_gt_idle_pg_print` for `powergate_info`.

## Risks
Residency wrap handling relies on sufficiently frequent reads; multiple wraps between reads cannot be reconstructed. Power-gating register reads intentionally avoid waking GT when already in C6, so printed status can be cached or partial. VF and PVC paths skip power-gating behavior. Forcewake acquisition failures can make diagnostics fail with `-ETIMEDOUT`.

## Test and Build Signals
Runtime validation includes `gtidle/name`, `idle_status`, and `idle_residency_ms` sysfs files on PF/non-VF GTs, increasing residency values across wrap boundaries, correct power-gating bits on media/render GTs, and suspend/resume preserving expected power-gating behavior.
