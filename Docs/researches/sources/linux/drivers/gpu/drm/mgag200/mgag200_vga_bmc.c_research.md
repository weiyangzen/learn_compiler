# Research: sources/linux/drivers/gpu/drm/mgag200/mgag200_vga_bmc.c

## Purpose
`mgag200_vga_bmc.c` initializes a VGA output path that can coordinate modesets with an attached BMC. It extends normal VGA connector setup with encoder atomic hooks for BMC stop/start, a fallback mode list when EDID is absent, and detection behavior that always reports a connected BMC path.

## Important APIs/Data Structures
- Public function: `mgag200_vga_bmc_output_init()`.
- Encoder helper callbacks: atomic disable, enable, and check.
- Connector helper callbacks: BMC-aware `get_modes` and `detect_ctx`.
- BMC helpers: `mgag200_bmc_stop_scanout()` and `mgag200_bmc_start_scanout()`.

## Control Flow
Encoder atomic check sets `mgag200_crtc_state.set_vidrst` from `mdev->info->sync_bmc`. Atomic disable stops BMC scanout if synchronization is enabled, and atomic enable restarts it. Connector mode enumeration first uses DDC; if no modes are found, it adds no-EDID modes up to the variant maximum and prefers 1024x768. Detection compares old EDID-backed state to current DDC status, increments the connector epoch on changes, and always returns connected.

## Dependencies
The file depends on DRM atomic, EDID, modeset helper, probe helper, mgag200 DDC, BMC helpers, and variant `mgag200_device_info` fields for `sync_bmc` and maximum mode dimensions.

## Integration Points
Most server-oriented variant pipeline initializers call this output initializer. The BMC encoder hooks interact with CRTC timing setup through `set_vidrst`, which is consumed by `mgag200_set_mode_regs()`.

## Risks
- Always reporting connected is correct for BMC visibility but can mask physical monitor absence.
- The fallback preferred mode is fixed at 1024x768 when any no-EDID mode can be added.
- BMC sync is conditional per variant; wrong `sync_bmc` values cause either unnecessary delays or unsafe handoff.
- Detection mutates `epoch_counter` based on EDID state transitions, so property updates rely on that logic staying consistent.

## Test/Build Signals
Build signals include all BMC and DDC helpers resolving. Runtime signals include connected status without EDID, fallback modes on BMC-only systems, safe modesets with `sync_bmc` variants, and correct hotplug/property updates when EDID appears or disappears.
