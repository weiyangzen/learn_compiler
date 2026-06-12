# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-usb-ss.c

## Purpose
This file implements a Qualcomm 28nm SuperSpeed USB PHY driver. It manages a simple MMIO-controlled USB SS PHY with clocks, regulators, optional reset controls, and power-on/off register sequencing.

## Important APIs/Data Structures
- `struct ssphy_priv` stores MMIO base, device, optional/common and PHY resets, two regulators, three clocks, and a mode field.
- `qcom_ssphy_do_reset()` handles either internal register reset or external reset controls.
- `qcom_ssphy_power_on()` and `qcom_ssphy_power_off()` are the PHY power ops.
- Clock names are `ref`, `ahb`, and `pipe`; regulator names are `vdd` and `vdda1p8`.

## Control Flow
Probe maps MMIO, initializes clock/reset/regulator handles, creates a generic PHY, attaches driver data, and registers an OF provider. If reset `com` exists, reset `phy` is required; otherwise the driver uses the PHY control register reset bit.

Power-on enables regulators and clocks, performs reset, selects the PCS clock, powers lane 0, enables reference PHY, and clears test power-down. Power-off clears lane/reference enables, asserts test power-down, and disables clocks/regulators.

## Dependencies
- Linux platform, PHY, MMIO, regulator, clock, reset, and OF APIs.
- Device-tree compatible: `qcom,usb-ss-28nm-phy`.
- DT must provide the MMIO resource, clocks, and regulators; reset controls are optional only in the legacy internal-reset case.

## Integration Points
- USB3 controller consumes the PHY through `of_phy_simple_xlate`.
- External reset-controller integration is supported when `com` and `phy` resets are present.
- The `pipe` clock is consumed as a regular clock rather than registered by this PHY.

## Risks
- `mode` is initialized but not used, suggesting no mode-sensitive behavior despite the field.
- Reset behavior changes based on optional reset presence; a missing `com` reset due to DT error silently falls back to register reset.
- Direct `writeb`/read-modify-write access to control registers assumes byte and word access are safe on this MMIO block.
- No PLL/status polling verifies that the PHY is ready after power-on.

## Test/Build Signals
- Build signal: compile the Qualcomm SS PHY driver.
- Probe signal: required clocks/regulators and optional reset combinations should resolve.
- Runtime signal: power-on should enable lane/reference bits and power-off should assert test power-down.
- USB signal: SuperSpeed enumeration should succeed after controller powers the PHY.
