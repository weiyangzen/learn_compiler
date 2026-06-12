# Research: sources/linux/drivers/gpu/drm/bridge/cros-ec-anx7688.c

## Purpose

This file implements a minimal ChromeOS EC ANX7688 HDMI-to-DisplayPort bridge shim. Its main behavior is to validate the chip/firmware over I2C and optionally filter modes based on firmware-reported DP bandwidth and lane count.

## Important APIs/Data Structures

- `struct cros_ec_anx7688` stores the I2C client, regmap, DRM bridge, and a `filter` flag.
- `cros_ec_anx7688_bridge_mode_fixup()` implements the bridge mode filter.
- `cros_ec_anx7688_bridge_funcs` exposes only `.mode_fixup`.
- Register constants define vendor/device ID, firmware version, DP bandwidth, and lane count locations.

## Control Flow

- Probe allocates the bridge, initializes I2C regmap, reads and validates vendor/device IDs, reads firmware version, enables filtering for firmware at or above version 0x0085, sets the bridge OF node, and adds the bridge.
- Mode fixup returns true without filtering on old firmware.
- When filtering is enabled, mode fixup bulk-reads bandwidth and lane count, rejects invalid values, computes total usable DP bandwidth with 8b/10b overhead, computes 8bpc RGB required bandwidth, and accepts only modes that fit.
- Remove just removes the DRM bridge.

## Dependencies

- DRM bridge and print helpers.
- I2C and regmap.
- ChromeOS EC firmware behavior that exposes ANX7688 state through the documented I2C registers.

## Integration Points

- Device tree compatible is `google,cros-ec-anx7688`.
- The bridge sits in a DRM bridge chain as a mode-filtering component.
- Firmware version determines whether DP bandwidth/lane registers are trusted.

## Risks

- Old firmware bypasses filtering for compatibility, so unsupported modes may reach hardware.
- Bandwidth calculation assumes 8bpc RGB input and may not model alternate formats or deeper color.
- If firmware reports zero bandwidth/lane count, the driver logs an error but accepts modes.
- It has no attach, HPD, EDID, or enable callbacks, so all physical behavior must be handled elsewhere.

## Test/Build Signals

- Probe should log a valid ANX7688 firmware version and reject wrong vendor/device IDs.
- Mode-fixup testing should cover firmware below and above 0x0085, invalid lane/bandwidth values, zero values, and modes near the available bandwidth threshold.
- Successful display operation depends on the surrounding bridge chain providing connector, HPD, and EDID behavior.
