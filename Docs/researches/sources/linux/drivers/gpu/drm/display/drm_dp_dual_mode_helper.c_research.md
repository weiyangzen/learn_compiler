# Research: sources/linux/drivers/gpu/drm/display/drm_dp_dual_mode_helper.c

## Purpose

This file provides helper functions for DisplayPort dual-mode, also called DP++, adapters and LSPCON devices. It reads and writes adapter registers over the DDC I2C bus, identifies adapter type, determines TMDS limits, controls TMDS output buffers, and changes LSPCON operating modes.

## Important APIs/Data Structures

Exported APIs include `drm_dp_dual_mode_read()`, `drm_dp_dual_mode_write()`, `drm_dp_dual_mode_detect()`, `drm_dp_dual_mode_max_tmds_clock()`, `drm_dp_dual_mode_get_tmds_output()`, `drm_dp_dual_mode_set_tmds_output()`, `drm_dp_get_dual_mode_type_name()`, `drm_lspcon_get_mode()`, and `drm_lspcon_set_mode()`.

Important types are `enum drm_dp_dual_mode_type`, `enum drm_lspcon_mode`, `struct i2c_adapter`, and `struct drm_device`. Register constants include `DP_DUAL_MODE_HDMI_ID`, `DP_DUAL_MODE_ADAPTOR_ID`, `DP_DUAL_MODE_MAX_TMDS_CLOCK`, `DP_DUAL_MODE_TMDS_OEN`, `DP_DUAL_MODE_LSPCON_CURRENT_MODE`, and `DP_DUAL_MODE_LSPCON_MODE_CHANGE`.

## Control Flow

Reads always start from register zero and discard bytes before the requested offset to tolerate adapters without sub-addressing. Writes allocate a buffer containing the offset followed by payload and perform a single I2C transfer.

Detection reads the HDMI ID and adapter ID, then classifies the device as unknown, type 1 DVI/HDMI, type 2 DVI/HDMI, or LSPCON. TMDS clock queries return no limit for native HDMI, a 165 MHz fallback for type 1 or failed type 2 queries, or a decoded type 2 register value. TMDS output control is a no-op for type 1 and a verified write/read retry loop for type 2 and LSPCON. LSPCON mode changes write the requested mode and poll until the status register matches or the timeout expires.

## Dependencies

The implementation depends on Linux I2C, delay/sleep helpers, memory allocation, DRM device logging, and public DP dual-mode register definitions. It is compiled as part of the DP helper object set under `CONFIG_DRM_DISPLAY_DP_HELPER`.

## Integration Points

DRM drivers with DP++ ports call these helpers through their DDC I2C adapter to detect dongles, enforce TMDS clock limits, enable or disable output buffers, and switch LSPCON devices between level-shifter and protocol-converter modes. The returned type names are useful for logging and diagnostics.

## Risks

Type 1 DVI adapters may implement no registers, so `UNKNOWN` can be ambiguous with native HDMI or unresponsive adapters. Some adapters misreport IDs or max clocks, requiring conservative fallback behavior. LSPCON devices can ignore initial writes in low-power states, which is why the TMDS path verifies writes. Mode-change timeout handling must be chosen by callers to avoid long stalls or false failures.

## Test/Build Signals

Build signals require DP helper support. Runtime signals include correct adapter classification from DDC transactions, conservative 165 MHz fallback on failed max-clock reads, verified TMDS output writes, successful LSPCON mode polling, and DRM debug/error logs for unexpected adapter IDs or failed I2C transactions.
