# Research: sources/linux/drivers/phy/st/phy-miphy28lp.c

## Purpose
This large driver implements the STiH407 MiPHY28LP multi-protocol transceiver for SATA, PCIe, and USB3. It handles per-port child PHYs, syscfg glue selection, reset control, PLL calibration, protocol-specific analog programming, optional SSC, impedance compensation, and readiness polling.

## Important APIs/Data Structures
`struct miphy28lp_dev` is the controller-level object with the syscfg regmap, mutex, and array of child PHYs. `struct miphy28lp_phy` stores per-port MMIO bases, pipe wrapper base, reset, DT tuning flags, syscfg offsets, SATA generation, and selected PHY type. Static `pll_ratio` and `miphy28lp_pll_gen` tables encode protocol and generation-specific analog values.

## Control Flow
Probe allocates controller state, counts child nodes, gets the `st,syscfg` regmap, creates one PHY per child, reads DT properties, and deasserts the MiPHY reset. Xlate validates one phandle argument, records the protocol type, and maps the named register resources for that protocol. `.init` serializes with a mutex, dispatches to SATA, PCIe, or USB3 initialization, writes syscfg mode bits, performs reset/setup, programs analog tables, configures PIPE wrapper registers where needed, and polls readiness.

## Dependencies
The driver uses generic PHY, OF child nodes and address translation, syscon/regmap, reset controls, relaxed MMIO access, polling helpers, and `dt-bindings/phy/phy.h`.

## Integration Points
Consumers select protocol with a one-cell PHY phandle argument. Child node `reg-names` must provide protocol-specific regions such as `sata-up`, `pcie-up`, `usb3-up`, and `pipew`. Syscfg offsets come from the `st,syscfg` property array.

## Risks
This driver has many hard-coded analog constants and ordered register sequences; refactoring without hardware validation is risky. Xlate has side effects: it records type and maps resources, so multiple consumers or conflicting protocol requests could race semantically. Some resource checks treat zero syscfg offsets as missing, which matters if a valid offset could be zero.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_MIPHY28LP`. Runtime signals include successful child PHY creation, no oscillator/compensation/ready poll timeout, and functional SATA/PCIe/USB3 links for each requested mode.
