# Research: sources/linux/drivers/gpu/drm/arm/malidp_drv.c

## Purpose
Provides the main Mali-DP DRM platform/component driver. It handles device allocation, mode config, framebuffer validation, atomic commit sequencing, writeback commit integration, IRQ setup, debugfs, PM, sysfs, OF matching, and module registration.

## Important APIs/Data Structures
- `malidp_driver` is the DRM driver with GEM DMA, dumb-create, fbdev, and optional debugfs hooks.
- `malidp_atomic_commit_tail()` sequences runtime PM, config-valid clearing, modeset disables, color/scaler updates, plane commits, writeback commits, modeset enables, config-valid wait, and cleanup.
- `malidp_fb_create()` validates AFBC framebuffer modifiers and sizes before delegating to `drm_gem_fb_create()`.
- `malidp_bind()` performs hardware resource discovery and DRM initialization.
- PM callbacks coordinate runtime and system suspend/resume around clocks and IRQ programming.

## Control Flow
Platform probe registers a component master for the remote output. Bind allocates `struct malidp_drm` and `struct malidp_hw_device`, maps registers, acquires clocks, attaches reserved memory, enables runtime PM, validates DT compatibility and address space, queries hardware, programs output color depth, initializes wait queues/config-valid state, initializes KMS objects and writeback, binds encoders, initializes IRQs and vblank, registers the DRM device, and starts clients. Atomic commit tail performs all hardware-facing atomic programming under runtime PM, using config-valid state and a wait queue to synchronize hardware consumption of new settings.

## Dependencies
- DRM core, atomic helpers, GEM DMA/fbdev helpers, KMS polling, vblank, managed allocation, and framebuffer helpers.
- Linux component, OF graph, platform resource, clock, debugfs, runtime PM, reserved memory, and sysfs APIs.
- Local Mali-DP CRTC, plane, writeback, register, and hardware abstraction files.

## Integration Points
- OF compatible strings select one entry from `malidp_device[]`.
- Encoder components bind through the CRTC port discovered from the OF graph.
- `malidp_mw_atomic_commit()` is integrated into the atomic commit tail between plane commit and modeset enable.
- Debugfs error stats are updated from IRQ paths in `malidp_hw.c`.
- `core_id` is exported as a read-only device attribute.

## Risks
- AFBC validation depends on exact modifier, alignment, pitch, and GEM-size calculations; accepting a bad buffer can lead to hardware reads beyond the object.
- Config-valid waits can time out and retry, leaving userspace commits apparently complete while hardware may not have latched changes.
- Runtime PM assumes suspend occurs only in config mode; violating this emits warnings and risks register access while clocks are off.
- Error unwind spans PM references, IRQ teardown, component unbind, OF node references, and reserved memory release.

## Test/Build Signals
- Build signal is `CONFIG_DRM_MALI_DISPLAY` or equivalent Mali-DP driver compilation.
- Probe logs should identify `ARM Mali-DP... version`.
- Runtime signals include sysfs `core_id`, debugfs error stats, AFBC framebuffer rejection logs, successful atomic commits, vblank events, and writeback completion events.
