# Research: sources/linux/drivers/gpu/drm/renesas/shmobile/shmob_drm_drv.h

## Purpose
This header defines the top-level SH-Mobile DRM private device and static configuration shared by driver, KMS, CRTC, and plane code.

## Important APIs and Data Structures
`struct shmob_drm_config` stores clock source and divider. `struct shmob_drm_device` owns platform data, config, MMIO base, clock, `lddckr` value, IRQ number, IRQ lock, DRM device, CRTC, encoder, and connector pointer. `to_shmob_device()` converts from DRM device to private state.

## Control Flow
Only inline conversion is present. Runtime control lives in the C files.

## Dependencies
It depends on platform data definitions, Linux spinlocks, and the SH-Mobile CRTC header.

## Integration Points
Probe fills this structure; CRTC code reads clock and connector fields; IRQ code uses the lock and CRTC; KMS uses the embedded DRM device, CRTC, encoder, and connector.

## Risks
The private object centralizes both OF and platform-data state, so code must check `pdata` before using legacy-only fields. The IRQ lock specifically protects the LCDC interrupt register, not all device state.

## Test and Build Signals
Compile coverage is broad across SH-Mobile DRM objects. Runtime evidence is consistent state sharing across probe, KMS setup, IRQ handling, and runtime PM.
