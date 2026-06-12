# Research: sources/linux/drivers/phy/renesas/phy-rcar-gen2.c

## Purpose
This file implements the Renesas R-Car Gen2 USB PHY driver, including RZ/G1C-specific behavior. It exposes two PHY choices per channel and multiplexes shared hardware between PCI/USB3/USB20/USBHS users through UGCTRL2 select fields.

## Important APIs/Data Structures
- `struct rcar_gen2_phy` represents one selectable PHY endpoint with a number and select value.
- `struct rcar_gen2_channel` groups two PHY endpoints sharing one select field and tracks `selected_phy`.
- `struct rcar_gen2_phy_driver` stores MMIO base, USBHS clock, spinlock, channel count, and channel array.
- `struct rcar_gen2_phy_data` supplies ops, select-value table, and channel count per compatible family.
- PHY ops are `rcar_gen2_phy_ops` for R-Car Gen2 and `rz_g1c_phy_ops` for RZ/G1C.
- `rcar_gen2_phy_xlate()` maps child-node phandles and args to the correct PHY object.

## Control Flow
Probe requires device tree, gets the `usbhs` clock, maps MMIO, allocates driver state, reads match data, allocates channels based on child count, and for each child reads `reg`, assigns select masks/values, creates two PHYs, and registers a custom provider.

`init` atomically claims a channel with `cmpxchg`, enables the shared clock, and updates UGCTRL2 under spinlock to select the requested PHY. `exit` disables the clock and releases the channel. Power-on/off for the normal path only affect USBHS selection and wait for PLL lock before connecting. RZ/G1C power-on/off use a fixed 340 us stabilization delay and slightly different LPSTS handling.

## Dependencies
- Linux PHY, platform, OF child node, clock, spinlock, atomic/cmpxchg, delay, and MMIO APIs.
- Compatible strings include `renesas,usb-phy-r8a77470`, `renesas,usb-phy-r8a7790`, `renesas,usb-phy-r8a7791`, `renesas,usb-phy-r8a7794`, and `renesas,rcar-gen2-usb-phy`.
- Child DT nodes must have valid `reg` values matching available channel data.

## Integration Points
- USB/PCI consumers request one of two PHYs per channel through phandle args.
- The driver enforces exclusive channel ownership so conflicting consumers cannot select different PHYs simultaneously.
- Shared `usbhs` clock and UGCTRL/UGCTRL2 registers coordinate with USBHS and PCI/USB3 blocks.

## Risks
- `selected_phy` is declared `int` but used with `cmpxchg`; this is intentional-looking but should be architecture-safe.
- Probe sets `dev_set_drvdata(dev, drv)` after provider registration, while xlate depends on drvdata; early xlate before return would fail.
- If `of_property_read_u32()` fails, the function returns `error`, which could be zero if only the range check failed after a successful read of an invalid channel number.
- Only USBHS path waits for PLL lock; other selections assume no power sequencing is needed.

## Test/Build Signals
- Build signal: `CONFIG_PHY_RCAR_GEN2` should compile this driver.
- Probe signal: valid child `reg` properties should create two PHYs per channel and register the provider.
- Runtime signal: simultaneous attempts to init both PHYs in one channel should return `-EBUSY` for the second.
- USBHS signal: power-on should observe `USBHS_UGSTS_LOCK` within 20 us and set `CONNECT`.
