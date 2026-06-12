# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dpio_phy.h

## Purpose

`intel_dpio_phy.h` declares the DPIO PHY interface used by Intel i915 display code for VLV, CHV, BXT, and GLK-era display PHY handling. It defines the common DPIO channel/PHY enums and exposes port/pipe mapping, PHY initialization, signal-level programming, lane optimization, reset, power, and wait helpers.

The header also provides no-op or safe fallback static inline definitions when `I915` is not defined, allowing non-i915 builds or reduced build configurations to include the header without linking the implementation.

## Important APIs and Data Structures

- `enum dpio_channel`: two possible DPIO channels, `DPIO_CH0` and `DPIO_CH1`.
- `enum dpio_phy`: three possible PHY identifiers, `DPIO_PHY0`, `DPIO_PHY1`, and `DPIO_PHY2`.
- BXT/GLK declarations:
  - `bxt_port_to_phy_channel()`
  - `bxt_dpio_phy_set_signal_levels()`
  - `bxt_dpio_phy_init()` / `bxt_dpio_phy_uninit()`
  - `bxt_dpio_phy_is_enabled()` / `bxt_dpio_phy_verify_state()`
  - `bxt_dpio_phy_calc_lane_lat_optim_mask()`
  - `bxt_dpio_phy_set_lane_optim_mask()` / `bxt_dpio_phy_get_lane_lat_optim_mask()`
- VLV/CHV mapping declarations:
  - `vlv_dig_port_to_channel()`
  - `vlv_dig_port_to_phy()`
  - `vlv_pipe_to_phy()`
  - `vlv_pipe_to_channel()`
- CHV declarations:
  - `chv_set_phy_signal_level()`
  - `chv_data_lane_soft_reset()`
  - `chv_phy_pre_pll_enable()`
  - `chv_phy_pre_encoder_enable()`
  - `chv_phy_release_cl2_override()`
  - `chv_phy_post_pll_disable()`
- VLV declarations:
  - `vlv_set_phy_signal_level()`
  - `vlv_phy_pre_pll_enable()`
  - `vlv_phy_pre_encoder_enable()`
  - `vlv_phy_reset_lanes()`
  - `vlv_wait_port_ready()`

## Control Flow

This header contains no runtime control flow in the normal `I915` path beyond declarations. The non-`I915` path provides static inline stubs that either do nothing or return conservative values. Most boolean query stubs return disabled or valid defaults: `bxt_dpio_phy_is_enabled()` returns `false`, `bxt_dpio_phy_verify_state()` returns `true`, and latency-mask getters return `0`.

The intended call flow is driven by modeset code: map port or pipe to DPIO identifiers, prepare/init PHYs before PLL/encoder enable, program signal/lane settings, and perform post-disable cleanup or readiness waits.

## Dependencies

The header includes only `<linux/types.h>` and forward-declares the display structures it needs: `intel_display`, `intel_encoder`, `intel_digital_port`, and `intel_crtc_state`, plus `enum pipe` and `enum port`. This keeps the header lightweight and avoids forcing large display headers into every includer.

## Integration Points

`intel_dpio_phy.c` is the primary implementation. The interface is consumed by DPLL code for VLV/CHV PLL register mapping and BXT PLL channel mapping, and by encoder/DDI code for signal levels, resets, lane latency optimization, and PHY preparation during modesets.

The `#ifdef I915` split makes this header part of the i915-specific display build boundary. Callers compiled outside the full i915 implementation can still compile but will not perform actual hardware programming.

## Risks

- The fallback stubs can hide missing build coverage if code unintentionally compiles without `I915`; they preserve compilation but not behavior.
- Enum values are shared across multiple platform generations, but their topology differs by platform. Callers must use the correct mapping helper rather than assuming port, pipe, PHY, and channel numbers align.
- The header exposes low-level sequencing helpers; misuse outside the intended enable/disable order can break display PHY state.

## Test and Build Signals

Build signals include successful compilation in both full i915 and stubbed configurations. Behavioral validation comes from the C implementation and its callers: modeset tests on VLV/CHV/BXT/GLK, DP/HDMI link training, DPIO register readout, and DRM state verification. Header-level regressions usually surface as missing prototypes, type mismatches, or callers accidentally depending on stub behavior.
