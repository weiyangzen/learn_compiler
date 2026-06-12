# Research: sources/linux/drivers/gpu/drm/msm/msm_debugfs.c

## Purpose
Creates msm DRM debugfs files for GPU snapshots, KMS/display snapshots, framebuffer listings, GEM/MM summaries, shrinker triggering, fault-injection controls, hangcheck/devfreq tuning, and stall-on-fault cooldown inspection.

## Important APIs and Data Structures
GPU snapshot state is wrapped in `struct msm_gpu_show_priv`. File operations include `msm_gpu_fops` for `gpu` and `msm_kms_fops` for `kms`. Public functions are `msm_debugfs_init()` and `msm_debugfs_late_init()`. Debugfs attributes include `shrink_fops` and `stall_reenable_time_fops`; DRM info lists expose `gem`, `mm`, and, under KMS, `fb`.

## Control Flow
Opening `gpu` locks the GPU, runtime-resumes it, initializes hardware, captures GPU state, and later prints/releases it under GPU lock. Opening `kms` serializes with `dump_mutex`, captures display snapshot state, and prints/frees it via seq file callbacks. `msm_debugfs_init()` creates common GEM/MM files, GPU files if a GPU platform device exists, KMS files if KMS exists, shrink control, and GEM fault-injection files. `msm_debugfs_late_init()` installs rd/perf debugfs after DRM minors exist.

## Dependencies
Compiled only under `CONFIG_DEBUG_FS`. Depends on DRM debugfs helpers, seq_file, fault-inject, fb helper/framebuffer APIs, msm GPU/KMS interfaces, GEM describe/shrinker helpers, rd/perf debugfs, and display snapshot helpers.

## Integration Points
Registered through the DRM driver's `.debugfs_init` hook and through late init after `drm_dev_register()`. It reads and controls fields in `struct msm_drm_private`, including hangcheck period, error IRQ disable, devfreq thresholds, shrinker state, and stall-on-fault state.

## Risks
Snapshot open paths can wake and initialize hardware, so debug reads are not passive. GPU/KMS snapshot lifetime is tied to file open/release correctness. The `shrink` file actively invokes the GEM shrinker and can affect memory residency. Debugfs files expose test knobs that can mask real hardware behavior, such as `disable_err_irq`. Code is conditionally compiled, so non-debugfs builds rely on stub declarations elsewhere.

## Test and Build Signals
Build with `CONFIG_DEBUG_FS=y` should create all files for the relevant GPU/KMS configuration. Runtime checks include reading `gem`, `mm`, `fb`, `gpu`, and `kms`; writing `shrink`; verifying fault-injection files exist; and confirming rd/perf late init succeeds on both primary and render minors.
