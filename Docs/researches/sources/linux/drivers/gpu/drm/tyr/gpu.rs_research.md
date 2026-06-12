# Research: sources/linux/drivers/gpu/drm/tyr/gpu.rs

## Purpose
Reads and represents Mali CSF GPU identity and feature registers for the Tyr Rust DRM driver, and powers on L2 cache slices.

## Important APIs and Data Structures
`GpuInfo` wraps `uapi::drm_panthor_gpu_info` and exposes `new()`, `log()`, `va_bits()`, and `pa_bits()`. `GpuId` decodes product, version, major, minor, and status fields. `GPU_MODELS` maps known product IDs to names. `l2_power_on()` controls L2 power registers.

## Control Flow
`GpuInfo::new()` reads identity, revision, feature, coherency, present-mask, and thread registers through `regs.rs`, fills the UAPI-compatible structure, and selects coherency. `log()` formats decoded model and feature information. `l2_power_on()` writes requested L2 masks, polls transition registers, and verifies ready state.

## Dependencies
Depends on local typed registers, driver `IoMem`, Rust kernel platform/device/delay/error APIs, and UAPI Panthor structure definitions.

## Integration Points
`driver.rs` calls GPU info creation/logging and L2 power-on during probe. `file.rs` exposes `GpuInfo` bytes to userspace queries.

## Risks
The code assumes layout equivalence with the C UAPI structure. Unknown GPU IDs only get fallback naming. Polling constants and L2 masks must match hardware behavior.

## Test and Build Signals
Signals include correct register reads under probe, meaningful GPU logs, successful L2 power-on without timeout, and query results matching the register-derived data.
