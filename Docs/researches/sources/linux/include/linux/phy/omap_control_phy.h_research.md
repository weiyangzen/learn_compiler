# Research: sources/linux/include/linux/phy/omap_control_phy.h

## Purpose
`omap_control_phy.h` defines the TI OMAP control-module interface used by OMAP USB, PIPE3, and PCIe PHY drivers to coordinate power, USB mode, and PCIe PCS control through SoC control registers.

## Important APIs/Data Structures
- `enum omap_control_phy_type` distinguishes OTGHS, USB2, PIPE3, PCIe, DRA7 USB2, and AM437 USB2 control layouts.
- `struct omap_control_phy` stores device, MMIO register pointers, system clock, and the selected control type.
- `enum omap_control_usb_mode` describes host, device, disconnect, and undefined USB modes.
- Register bit and mask macros describe power-down bits, OTG validity signals, PIPE3 clock command/frequency fields, TX/RX power states, PCIe PCS delay, and AM437-specific OTG bits.
- Public helpers are `omap_control_phy_power()`, `omap_control_usb_set_mode()`, and `omap_control_pcie_pcs()` when `CONFIG_OMAP_CONTROL_PHY` is enabled, with no-op stubs otherwise.

## Control Flow
Consumers call the helper matching the hardware operation they need. The implementation, outside this header, writes control-module MMIO fields based on `struct omap_control_phy` type and requested mode/power state. Disabled builds compile calls away via empty inline stubs.

## Dependencies
The header relies on kernel device, clock, MMIO, and bit macro types made available through normal driver include context. It is gated by `CONFIG_OMAP_CONTROL_PHY`.

## Integration Points
It integrates OMAP-specific control-module registers with generic PHY/USB/PCIe drivers. USB PHY drivers use it to set host/device/disconnect state and power; PIPE3 and PCIe paths use it for power control and PCS delay programming.

## Risks
Register definitions are SoC-specific, so using the wrong `omap_control_phy_type` can write incorrect fields. Disabled stubs silently do nothing, which is acceptable for optional builds but risky if a platform requires the control module for functional PHY power-up.

## Test/Build Signals
Builds should cover both `CONFIG_OMAP_CONTROL_PHY=y/m` and disabled cases. Runtime signals include USB role switching, PHY power transitions, PIPE3 clock configuration, and PCIe link training on affected TI SoCs.
