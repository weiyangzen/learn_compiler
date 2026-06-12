# Research: sources/linux/drivers/reset/reset-rzg2l-usbphy-ctrl.c

## Purpose
Controls Renesas RZ/G2L USB PHY port resets and associated PHY power readiness setup. It also creates a child VBUS regulator platform device for the USB PHY control block.

## Important APIs/Data Structures
`struct rzg2l_usbphy_ctrl_priv` holds the reset controller, upstream reset control, MMIO base, optional power-ready `regmap_field`, child platform device, and spinlock. Reset ops implement assert, deassert, and status for two ports.

## Control Flow
Probe maps registers, creates a small regmap for `VBENCTL`, optionally enables the SYS/C power-ready bit from `renesas,sysc-pwrrdy`, deasserts the parent reset, enables runtime PM, initializes PLL and port resets, registers two reset lines, and adds `rzg2l-usb-vbus-regulator`. Suspend warns if either port is deasserted, powers down runtime PM, asserts parent reset, and clears power-ready; resume reverses this and reinitializes reset state.

## Dependencies
Uses MMIO, regmap, syscon phandle arguments, reset controls, runtime PM, platform child devices, and reset-controller core.

## Integration Points
OF compatibles are `renesas,rzg2l-usbphy-ctrl` and `renesas,r9a08g045-usbphy-ctrl`. Reset consumers select port 0 or 1 with one reset cell. The child regulator inherits the OF node.

## Risks
The driver coordinates PLL reset with both port resets, so incorrect sequencing can disturb active PHY users. Suspend with deasserted resets is explicitly warned. The power-ready phandle mask must contain exactly one bit.

## Test/Build Signals
Build requires PM, regmap, syscon, and reset APIs. Runtime signals include successful parent reset deassert, reset controller registration, child regulator registration, and clean suspend/resume paths.
