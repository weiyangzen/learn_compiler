# Research: sources/linux/drivers/phy/st/phy-stih407-usb.c

## Purpose
This file implements the STiH407 USB2 picoPHY provider. It programs syscfg parameter/control registers and manages global and per-port resets for a single generic PHY instance.

## Important APIs/Data Structures
`struct stih407_usb2_picophy` stores the PHY, syscfg regmap, device, global reset, port reset, and syscfg register offsets. `stih407_usb2_picophy_data` exposes `.init` and `.exit`.

## Control Flow
Probe obtains shared `global` reset and exclusive `port` reset, asserts the port reset by default, looks up the `st,syscfg` phandle with two arguments, stores parameter/control offsets, creates the PHY, and registers a simple provider. Init deasserts global reset, writes default control and parameter values, then deasserts port reset. Exit asserts only the port reset.

## Dependencies
The driver uses reset controls, syscon/regmap phandle args, generic PHY, platform device, and OF.

## Integration Points
The compatible is `st,stih407-usb2-phy`. Device tree provides `st,syscfg` with parameter and control register offsets, plus `global` and `port` resets. USB2/USB3 controllers consume the simple PHY.

## Risks
Global reset is intentionally not asserted on exit because other ports may share it; incorrect reset topology in DT can affect sibling ports. The default parameter value is a full-register mask write, so it overwrites all parameter bits.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_STIH407_USB`. Runtime signals include successful syscfg phandle parsing, reset deassertion during init, port reset assertion during exit, and USB2 link operation.
