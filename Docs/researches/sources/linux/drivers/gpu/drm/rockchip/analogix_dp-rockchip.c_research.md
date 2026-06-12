# Research: sources/linux/drivers/gpu/drm/rockchip/analogix_dp-rockchip.c

## Purpose
This file is the Rockchip SoC adapter for the Analogix DisplayPort/eDP bridge core. It creates a DRM encoder, maps Rockchip GRF fields for VOP routing and eDP mode, manages clocks/resets, delegates link/display handling to Analogix DP, and supports RK3288, RK3399, and RK3588 eDP/DP variants.

## Important APIs/data structures
`struct rockchip_dp_device` stores DRM device state, Rockchip encoder, clocks, resets, GRF regmap, chip data, Analogix platform data, and the probed Analogix device. `struct rockchip_dp_chip_data` records SoC-specific `lcdc_sel` and `edp_mode` GRF fields plus chip type and register base. Key callbacks include `rockchip_dp_poweron()`, `rockchip_dp_powerdown()`, `rockchip_dp_get_modes()`, encoder atomic enable/disable/check functions, component bind/unbind, and `rockchip_dp_probe()`.

## Control flow
Probe matches chip data by compatible and MMIO base address, fills Analogix platform callbacks, parses GRF/clocks/resets, probes the Analogix core, and populates the DP AUX bus. Link-panel completion adds the component. Component bind creates a simple DRM encoder, records the CRTC endpoint ID, assigns it to Analogix platform data, and calls `analogix_dp_bind()`. Atomic enable enables the GRF clock, determines the active endpoint, logs the selected VOP, writes the LCDC selection field, then disables the GRF clock. Power-on enables pclk, pulses resets, and sets eDP mode when applicable.

## Dependencies
The file depends on Linux component framework, OF graph parsing, regmap/syscon GRF access, clocks, resets, runtime PM, DRM simple encoder helpers, DP AUX bus helpers, and `drm/bridge/analogix_dp.h`. It also depends on Rockchip encoder state from `rockchip_drm_drv.h`.

## Integration points
It registers `rockchip_dp_driver`, which is conditionally included by Rockchip DRM. The encoder atomic check writes Rockchip CRTC output state (`ROCKCHIP_OUT_MODE_AAAA`, eDP connector type, bpc). The Analogix bridge core owns low-level DP behavior, while this file supplies platform power and mode callbacks.

## Risks
Chip selection relies on matching the DT resource start address against chip-data entries. Early returns in atomic enable after enabling `grfclk` must avoid leaking the clock; the path after `drm_of_encoder_active_endpoint()` returns can exit without disabling it. YUV display formats are forcibly rewritten to RGB in `get_modes()`. Reset, pclk, and optional APB reset sequencing is hardware-sensitive.

## Test/build signals
Build requires `ROCKCHIP_ANALOGIX_DP` and selected Analogix/DP helpers. Runtime signals include successful AUX population, panel/bridge discovery or accepted DP mode operation, correct VOP mux selection in GRF, valid eDP modes after YUV filtering, and suspend/resume through `analogix_dp_suspend()`/`analogix_dp_resume()`.
