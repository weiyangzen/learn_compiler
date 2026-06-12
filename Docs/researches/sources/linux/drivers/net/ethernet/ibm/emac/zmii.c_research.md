# Research: sources/linux/drivers/net/ethernet/ibm/emac/zmii.c

## Purpose

`zmii.c` implements the ZMII bridge helper for IBM 4xx EMAC systems using MII, RMII, or SMII modes. It configures bridge inputs, routes MDIO, applies speed selection, and supports ethtool register dumps.

## Important APIs/Data Structures

- `zmii_valid_mode()`, `zmii_mode_name()`, and `zmii_mode_mask()` validate and translate PHY interface modes.
- `zmii_attach()` selects or autodetects the bridge-wide mode, enforces one mode across users, enables an input, and reports the selected mode back to the EMAC core.
- `zmii_get_mdio()` selects one input for MDIO by clearing all MDI bits and setting the requested one.
- `zmii_put_mdio()` releases the bridge mutex acquired by `get_mdio()`.
- `zmii_set_speed()` updates SSR speed bits for 10/100 operation.
- `zmii_probe()` maps registers, saves firmware FER for mode autodetection, disables inputs, and publishes driver data.

## Control Flow

The EMAC module registers the ZMII platform driver before EMAC probing. ZMII probe leaves the bridge quiescent but saves boot state. EMAC probe calls `zmii_attach()` when a phandle is present; if the configured mode is absent, the bridge may infer MII/RMII/SMII from saved FER for backward compatibility. During MDIO transactions, the EMAC core brackets access with get/put. During link configuration, EMAC calls `zmii_set_speed()`. Detach disables the input and decrements the user count.

## Dependencies

The file depends on platform/OF matching, MMIO access, ethtool subheader definitions through `core.h`, PHY interface modes, and the EMAC debug macros pulled through `core.h`.

## Integration Points

`core.c` uses ZMII phandle/channel properties to route low-speed EMAC ports, possibly update `dev->phy_mode`, route shared MDIO, update speed on link changes, and include ZMII registers in ethtool dumps.

## Risks

All active inputs must share one mode, so inconsistent device-tree configuration causes attach failure. Autodetection from firmware FER is for backward compatibility and can hide bad or stale board descriptions. MDIO lock balance is critical because get/put hold the bridge mutex across EMAC STACR operations. Unsupported modes may still increment users when ZMII is only needed for MDIO.

## Test/Build Signals

Build requires `CONFIG_IBM_EMAC_ZMII` for real support. Runtime signals include ZMII initialization logs, bridge mode notice, EMAC probe success with ZMII phandles, MDIO reads working through selected input, speed bit updates for 10/100 links, and ethtool dumps containing the ZMII component.
