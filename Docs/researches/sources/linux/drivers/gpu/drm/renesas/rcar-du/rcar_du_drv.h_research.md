# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_drv.h

## Purpose
`rcar_du_drv.h` is the central private header for the R-Car DU DRM driver. It defines feature/quirk flags, output routing data, per-SoC information, the main device object, MMIO helpers, and output-name API.

## Important APIs/Data Structures
- Feature flags include CRTC IRQ/clock, VSP1 source, interlaced support, TVM sync, and no-blending behavior.
- Quirk flag `RCAR_DU_QUIRK_ALIGN_128B` controls framebuffer pitch alignment.
- `enum rcar_du_output` lists DPAD, DSI, HDMI, LVDS, TCON, and max output IDs.
- `struct rcar_du_output_routing` stores possible CRTC mask and DT port number.
- `struct rcar_du_device_info` stores generation, flags, channel mask, routes, encoder counts, VSP RPF count, DPLL mask, DSI clock mask, and LVDS clock mask.
- `struct rcar_du_device` embeds `struct drm_device` and owns MMIO, CRTCs, groups, CMMs, VSPs, bridge pointers, properties, and routing state.

## Control Flow
- Inline helpers convert DRM device to DU device, test features/quirks, and read/write MMIO.
- Runtime flow is implemented in C files using these shared objects and helpers.

## Dependencies
- Includes Linux kernel/wait headers, DRM device header, and local CMM/CRTC/group/VSP headers.
- Forward-declares clock, device, bridge, property, and device-link types.

## Integration Points
- Included by every core R-Car DU C file in this subset.
- Carries SoC capability data from `rcar_du_drv.c` into KMS, plane, group, CRTC, and encoder logic.
- Holds global mutable routing state such as DPAD source and VSPD1 sink.

## Risks
- `struct rcar_du_device` is the cross-module ownership boundary; adding fields affects initialization and cleanup order.
- Feature and quirk flags drive multiple independent paths, so incorrect flags can cause subtle build-clean runtime failures.
- The shared routing state must be updated consistently during atomic commits and group setup.

## Test/Build Signals
- Compile-time validation comes from all core DU objects sharing this header.
- Runtime validation includes mode setup across multiple SoC generations and feature combinations.
