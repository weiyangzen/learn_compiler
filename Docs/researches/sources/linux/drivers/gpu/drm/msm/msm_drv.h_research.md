# Research: sources/linux/drivers/gpu/drm/msm/msm_drv.h

## Purpose
Provides the central declarations, shared private driver state, feature toggles, helpers, and cross-subsystem prototypes for the msm DRM driver.

## Important APIs and Data Structures
`struct msm_drm_private` is the key shared state: DRM device, KMS/GPU pointers, GPU platform device, debug states, global GEM memory accounting, object list, GEM LRUs, shrinker, hangcheck/devfreq knobs, and stall-on-fault state. The header declares atomic, KMS, MMU, GEM, PRIME, framebuffer, HDMI/DSI/DP/MDP/DPU/MDSS registration, debugfs, IO mapping, ICC, hrtimer work, driver probe/remove, and display driver selection APIs. It defines helper macros such as `DBG`, `VERB`, `UERR`, `FIELD`, `COND`, `align_pitch()`, and `timeout_to_jiffies()`.

## Control Flow
As a header, it does not own runtime flow, but it shapes control flow by providing conditional inline stubs for disabled display/debug subsystems and by defining shared helper behavior used across driver files. `timeout_to_jiffies()` converts absolute ktime timeouts into bounded jiffies for fence waits.

## Dependencies
Includes broad Linux and DRM headers for clocks, component framework, PM, device tree, IOMMU, kthreads, DRM atomic, DSC, GEM, and msm UAPI. Many declarations depend on structs implemented outside this subset.

## Integration Points
This header is included by nearly every msm DRM file in this subset. It is the contract boundary between main driver, GEM, PRIME, framebuffer, debugfs, HDMI, KMS, GPU, and display subdrivers. Conditional stubs let code compile when HDMI/DSI/DP/MDP/DPU/MDSS or debugfs features are disabled.

## Risks
Because `struct msm_drm_private` is shared widely, layout and locking comments are important for correctness. The GEM LRU lock ordering note influences shrinker and object code. Conditional stubs must match real function signatures or build failures appear only in certain Kconfig combinations. Helper macros such as `FIELD()` assume generated register macro naming conventions.

## Test and Build Signals
Build matrix coverage across Kconfig combinations is the main signal: KMS/no-KMS, HDMI/DSI/DP enabled or disabled, debugfs enabled or disabled, and split GPU/KMS. Runtime validation comes indirectly through users of shared helpers, especially GEM LRU behavior, timeout conversions, and subsystem registration.
