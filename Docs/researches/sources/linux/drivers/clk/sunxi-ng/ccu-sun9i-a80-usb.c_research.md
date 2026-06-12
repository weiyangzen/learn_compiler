# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun9i-a80-usb.c

## Purpose
This file implements the A80 USB CCU sub-driver. It exports bus, OHCI, PHY, and HSIC gates plus the associated reset lines for the USB clock island.

## Important APIs/Data Structures
- `clk_parent_hosc[]` and `clk_parent_bus[]` use `struct clk_parent_data` to bind gates to firmware-named parents.
- `SUNXI_CCU_GATE_DATA` instances define bus HCI gates, OHCI gates, PHY gates, and HSIC gates.
- `sun9i_a80_usb_clks[]`, `sun9i_a80_usb_hw_clks`, and `sun9i_a80_usb_resets[]` define the exported inventory.
- `sun9i_a80_usb_clk_desc` packages everything for generic registration.

## Control Flow
- Static declarations encode the USB register layout.
- `sun9i_a80_usb_clk_probe()` maps registers, obtains the external `"bus"` clock, enables it so the register block is accessible, then calls `devm_sunxi_ccu_probe()`.
- On registration failure it disables the bus clock before returning.

## Dependencies
- Linux clock/provider, platform, and MMIO APIs.
- Local gate/reset/common CCU helpers.
- A80 USB binding IDs from `ccu-sun9i-a80-usb.h`.

## Integration Points
- Matches `allwinner,sun9i-a80-usb-clks`.
- Consumes a parent bus clock from another provider and then exports USB-local clocks/resets to host, PHY, and HSIC consumers.

## Risks
- The driver assumes the bus clock is sufficient to make the whole USB CCU register block accessible.
- Parent-data based initialization depends on the expected firmware names being present.
- Missing reset/clock table alignment would break peripheral bring-up even if probe succeeds.

## Test/Build Signals
- Build signal is clean compilation with `struct clk_parent_data` gate helpers and CCU reset support.
- Runtime signals are successful probe and functioning USB clock/reset consumers.
- Clear failure points are register mapping, missing bus clock, or generic CCU registration errors.
