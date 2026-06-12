# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_mic.c

## Purpose
This file implements the Exynos5433 MIC display bridge. MIC appears between the LCD pipeline and downstream display path, programming compression/timing registers, sysreg routing, command/video mode selection, clocks, runtime PM, and DRM bridge attachment.

## Important APIs/data structures
- `struct exynos_mic` stores device, MMIO registers, sysreg regmap, two clocks, command-mode flag, current `videomode`, DRM bridge, and enabled state.
- `mic_bridge_funcs` implements `.mode_set`, `.pre_enable`, and `.post_disable`.
- `mic_set_path()` updates display sysreg mux bits for RGB or I80 path and MIC on/off state.
- `mic_sw_reset()`, timing helpers, and `mic_set_reg_on()` program the MIC hardware.
- Component bind finds the LCD encoder matching the LCD CRTC and attaches the MIC bridge.

## Control flow
Probe allocates a managed DRM bridge object, maps MMIO from device tree, obtains the display syscon regmap and required clocks, registers the bridge, enables runtime PM, and adds a component. On bind, it locates the LCD CRTC and an encoder whose possible CRTC mask matches, then attaches the MIC bridge. Mode set converts the DRM mode to `videomode` and reads the CRTC `i80_mode` flag. Pre-enable resumes clocks, enables the sysreg path, resets MIC, programs timing and image/output size, enables MIC registers, and marks enabled. Post-disable clears the sysreg path and drops runtime PM.

## Dependencies
The file depends on Linux clocks, component framework, delays, syscon/regmap, OF address/graph, platform device, runtime PM, DRM bridge/encoder/print APIs, video mode conversion, and local Exynos driver/CRTC headers.

## Integration points
The master driver registers `mic_driver` as a component. DSI controls command/video mode by setting the LCD CRTC `i80_mode`; MIC reads that in mode set. FIMD and downstream encoders must exist before MIC can attach to the matching encoder.

## Risks
Bridge attach depends on matching `encoder->possible_crtcs` exactly to the LCD CRTC mask; unusual multi-CRTC masks could prevent attach. Sysreg read/write failures only log and return from helper functions, so partial path programming can happen. Pre-enable handles reset failure by dropping runtime PM but leaves sysreg path enabled until later cleanup paths. Global `mic_mutex` serializes all MIC instances, which is simple but can over-constrain multi-instance hardware.

## Test/build signals
Build coverage requires `CONFIG_DRM_EXYNOS_MIC`. Runtime signals include bridge registration/attachment, successful clock enable, MIC reset completion, correct RGB vs I80 mux programming, and balanced pre-enable/post-disable runtime PM.
