# Research: sources/linux/drivers/phy/marvell/phy-mvebu-a3700-comphy.c

## Purpose
- Implements the Armada 3700 COMPHY provider for three multiplexed SerDes lanes.
- Supports USB3 host, SATA, PCIe, and Ethernet SGMII/1000Base-X/2500Base-X modes with lane-specific selector and power sequences.

## Important APIs/Data Structures
- `mvebu_a3700_comphy_modes[]` is the allowed lane/mode/submode matrix.
- `struct mvebu_a3700_comphy_priv` holds the shared selector registers, direct lane0/lane1 register bases, indirect lane2 access window, selector spinlock, and reference-clock flag.
- `struct mvebu_a3700_comphy_lane` records lane id, selected mode/submode, and TX/RX polarity inversion.
- `comphy_lane_reg_set()` and `comphy_lane_reg_poll()` hide direct versus indirect lane register access.
- `mvebu_a3700_comphy_ops` implements `.set_mode`, `.power_on`, and `.power_off`.

## Control Flow
- Probe maps the named `comphy`, `lane1_pcie_gbe`, `lane0_usb3_gbe`, and `lane2_sata_usb3` resources, optionally samples the `xtal` clock rate, creates child PHYs from `reg`, initializes lane state, and powers all lanes off.
- `set_mode` validates against `mvebu_a3700_comphy_modes[]`, refuses active mode changes, and records the requested mode.
- Power-on dispatches to SATA, Ethernet, USB3, or PCIe helpers. Each helper sets the COMPHY selector, programs PLL/refclock/data-width/polarity fields, releases resets, and polls PLL or PCLK readiness.
- Power-off applies conservative lane-specific shutdowns for all possible functions on the lane.

## Dependencies
- Uses generic PHY, OF child nodes and phandle arguments, named MMIO resources, optional clock framework access, spinlocks, Linux bitfield helpers, and polling helpers.
- Ethernet mode relies on large static GbE initialization tables when a 40 MHz reference clock is detected.

## Integration Points
- Consumers pass phandle arguments for port and polarity flags through `mvebu_a3700_comphy_xlate()`.
- USB3, SATA, PCIe, and Ethernet MAC drivers request modes through generic PHY `set_mode()` before power-on.

## Risks
- Selector updates are shared state; the driver protects them with a spinlock but invalid lane/mode pairings fail at runtime.
- Lane2 uses indirect register access, increasing the chance of address/data sequencing mistakes.
- Reference-clock assumptions matter: missing `xtal` falls back to 25 MHz behavior.
- USB3 power-off is intentionally a no-op because the MAC handles low state.

## Test/Build Signals
- OF compatible `marvell,comphy-a3700` and module platform registration are build/autoload signals.
- Runtime signals are successful PHY mode validation and absence of PLL/PCLK timeout messages during consumer bring-up.
