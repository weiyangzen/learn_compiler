# Research: sources/linux/include/linux/usb/tegra_usb_phy.h

## Purpose
Declares Tegra USB PHY configuration structures and state used by Tegra USB PHY drivers.

## Important APIs/Data Structures
`struct tegra_phy_soc_config` describes SoC-level capabilities and tuning. `struct tegra_utmip_config` stores UTMIP pad/analog timing values. `enum tegra_usb_phy_port_speed` records port speed. `struct tegra_usb_phy` ties device, clocks, resets, GPIOs, configuration, register base, and runtime state together for the Tegra PHY implementation.

## Control Flow
Tegra PHY probe reads SoC and UTMIP configuration, acquires clocks/resets/GPIOs, programs PHY registers, and reports port speed/state to USB controller glue.

## Dependencies
Depends on Tegra SoC clock/reset/GPIO infrastructure and the legacy USB PHY framework in the consuming implementation.

## Integration Points
Integrates NVIDIA Tegra USB PHY hardware with Tegra EHCI/UDC or other USB controller drivers, board tuning data, and power-management sequencing.

## Risks
Analog tuning and clock/reset sequencing are SoC-specific. Incorrect values can cause marginal signal integrity or failed enumeration. GPIO and regulator ownership must match board design.

## Test/Build Signals
Signals include Tegra PHY probe, register programming, clock/reset sequencing, low/full/high-speed detection, controller enumeration, and suspend/resume across Tegra SoC variants.
