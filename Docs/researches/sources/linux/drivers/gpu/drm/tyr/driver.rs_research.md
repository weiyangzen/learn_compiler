# Research: sources/linux/drivers/gpu/drm/tyr/driver.rs

## Purpose
Implements the Rust platform and DRM driver glue for Tyr, including probe, hardware resource acquisition, soft reset, DRM device registration, and drop-time cleanup.

## Important APIs and Data Structures
Defines `TyrDrmDriver`, `TyrDrmDevice`, `TyrPlatformDriverData`, `TyrDrmDeviceData`, `IoMem`, clock/regulator holder structs, the OF table, `issue_soft_reset()`, and the `drm::Driver` implementation. Driver data owns the DRM device, MMIO devres, GPU info, clocks, and regulators.

## Control Flow
Probe enables mandatory clocks/regulators, maps the register resource, issues a soft reset by clearing and masking GPU interrupts and waiting for reset completion, reads and logs GPU information, powers on L2, constructs DRM device data, registers the DRM device, and returns pinned platform state. Drop handlers unregister DRM and disable regulators/clocks.

## Dependencies
Uses Rust kernel platform, OF, DRM, device resource, clock, regulator, delay, IO memory, and pinned initialization APIs. It depends on local `gpu`, `regs`, `file`, and `gem` modules.

## Integration Points
The crate root registers this platform driver. `gpu.rs` provides GPU discovery and L2 power-on, `regs.rs` provides typed register access, `file.rs` supplies per-file behavior, and `gem.rs` supplies the DRM object type.

## Risks
Probe ordering is critical because reset and GPU info reads require clocks, regulators, and MMIO. Soft-reset polling can fail on unsupported hardware. Drop paths must mirror acquired resources without double-disabling.

## Test and Build Signals
Signals include Rust build success, OF match on `rockchip,rk3588-mali` or `arm,mali-valhall-csf`, successful DRM registration, reset completion logs, and clean drop/unregister behavior.
