# Research: sources/linux/drivers/net/ethernet/ti/cpsw-phy-sel.c

## Purpose
- Implements the built-in TI CPSW PHY interface selector platform driver.
- Programs SoC control-module GMII select bits so CPSW slave ports use MII, RMII, or RGMII according to the requested PHY interface mode.

## Important APIs/Data Structures
- `struct cpsw_phy_sel_priv` stores the device, mapped `gmii_sel` register, `rmii_clock_external` flag, and SoC-specific selection callback.
- `cpsw_gmii_sel_am3352()` handles AM3352/AM43-style register layout, including RMII external clock bits and RGMII internal-delay mode bits.
- `cpsw_gmii_sel_dra7xx()` handles DRA7xx layout, where slave 0 and 1 modes occupy different bit positions and RMII external clock is unsupported.
- `cpsw_phy_sel()` is exported for CPSW drivers to select a PHY mode for a slave port.
- `cpsw_phy_sel_probe()` binds compatible nodes and maps the named `gmii-sel` resource.

## Control Flow
- Probe matches the OF node to select the SoC-specific callback, allocates driver private data, maps the `gmii-sel` resource, reads the `rmii-clock-ext` property, and stores private data on the platform device.
- `cpsw_phy_sel()` finds the selector node via `cpsw-phy-sel` phandle or child node, searches the platform bus for the matching bound selector device, retrieves private data, invokes the SoC-specific callback, releases the device, and drops the OF node reference.
- AM3352 selection reads the GMII select register, maps unsupported modes to MII with a warning, sets mode bits based on `slave * 2`, optionally sets RMII external clock and RGMII IDMODE bits, then writes the updated register.
- DRA7xx selection maps slave 0 to bits 0-1 and slave 1 to bits 4-5, rejects invalid slave IDs, warns unsupported modes to MII, logs if RMII external clock was requested, then writes the updated register.

## Dependencies
- Includes platform device, init, netdevice, PHY, and OF APIs.
- Includes local `cpsw.h` for the exported function declaration context.
- Uses `builtin_platform_driver()`, so the selector is built into the kernel rather than registered as a loadable module in this source.

## Integration Points
- Called by CPSW MAC drivers during port initialization to align SoC pin/control muxing with the selected `phy_interface_t`.
- Device-tree integration depends on compatibles `ti,am3352-cpsw-phy-sel`, `ti,dra7xx-cpsw-phy-sel`, or `ti,am43xx-cpsw-phy-sel`, a `gmii-sel` MMIO resource, and either a `cpsw-phy-sel` phandle from the CPSW node or a child node fallback.

## Risks
- In `cpsw_phy_sel()`, if `bus_find_device()` fails, the code calls `dev_err(dev, ...)` after `dev` has been overwritten with `NULL`, which is a null-device logging bug and potential crash.
- Unsupported PHY modes silently fall back to MII after a warning, which may hide device-tree errors until link fails.
- DRA7xx supports only slave 0 and 1; invalid slave IDs log and return without programming.
- AM3352 mask logic depends on `slave` bit positions; callers must pass the expected zero-based slave index.

## Test/Build Signals
- Build signals include successful built-in platform-driver registration and export of `cpsw_phy_sel()`.
- Runtime signals include selector probe success, successful `gmii-sel` resource mapping, no unsupported-mode warnings for valid device trees, correct GMII select register updates for MII/RMII/RGMII modes, and expected behavior for RMII external clock and RGMII delay modes.
