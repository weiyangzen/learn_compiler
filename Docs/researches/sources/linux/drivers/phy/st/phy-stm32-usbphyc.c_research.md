# Research: sources/linux/drivers/phy/st/phy-stm32-usbphyc.c

## Purpose
This driver controls the STM32 USB high-speed PHY controller and its child UTMI PHY ports. It manages the shared PLL and analog regulators, per-port VBUS, port tuning, a 48 MHz clock provider, UTMI switch selection, reset handling, and resume restoration.

## Important APIs/Data Structures
`struct stm32_usbphyc` stores controller state: MMIO, input clock, reset, child PHY array, analog regulators, PLL consumer count, 48 MHz clock hardware, and UTMI switch state. `struct stm32_usbphyc_phy` stores per-port PHY, VBUS regulator, index, active flag, and cached tuning value. `stm32_usbphyc_phy_ops` exposes init/exit and power on/off.

## Control Flow
Probe maps the controller, enables the input clock, resets or forces PLL off, gets supplies, creates one PHY per child node, reads `reg`, optional VBUS, and tuning properties, registers the PHY provider, and registers the `ck_usbo_48m` clock. PHY init enables the shared PLL with regulator and consumer-count management, verifies lock through the monitor register, and marks the port active. PHY exit decrements the PLL consumer count and disables regulators when last user exits. Xlate also configures the UTMI switch for port 1.

## Dependencies
The driver depends on clk provider APIs, regulators, reset controls, generic PHY, OF child nodes, platform MMIO, polling helpers, and units helpers.

## Integration Points
The compatible is `st,stm32mp1-usbphyc`. Child PHY nodes provide `reg` indexes and optional tuning properties. USB host/OTG controllers consume child PHYs; other clock consumers may use the exported `ck_usbo_48m` provider.

## Risks
The shared PLL is reference-counted across PHY ports and the 48 MHz clock; imbalance can leave regulators enabled or disable a live user. The UTMI switch can only be set once per boot unless the same value is requested. Many tuning properties accept numeric enum values, so bad DT values only warn and fall back partially.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_STM32_USBPHYC`. Runtime signals include PLL reset/lock success, child PHY provider lookup by node, correct UTMI switch arbitration, 48 MHz clock registration, and resume restoring switch/tuning registers.
