# Research: sources/linux/drivers/phy/ti/phy-am654-serdes.c

## Purpose
This file implements the TI AM654x SERDES PHY platform driver. It exposes one generic PHY that can be requested as PCIe or USB3 through the OF PHY translation arguments, programs SERDES analog/register settings for that protocol, controls PLL/TX/RX state, and registers three SERDES reference-clock mux outputs.

## Important APIs and Data Structures
`struct serdes_am654` is the device context: MMIO regmap, preallocated `regmap_field` array, mux control, busy/type state, output clocks, and OF node. `struct serdes_am654_clk_mux` wraps `clk_hw` plus regmap details for custom mux clock operations. `serdes_am654_reg_fields` maps named fields such as `PLL_ENABLE`, `PLL_OK`, `POR_EN`, `TX0_ENABLE`, and `CMU_OK_I_0` onto SERDES registers. The generic PHY ops are `reset`, `init`, `power_on`, `power_off`, and `release`. The clock ops implement `get_parent` and `set_parent` over a 16-entry SERDES clock distribution table.

## Control Flow
Probe maps the SERDES resource, creates an MMIO regmap, obtains a mux control, allocates all regmap fields, registers three output clocks from `clock-output-names`, enables runtime PM, creates the PHY, and registers a custom OF PHY provider. `serdes_am654_xlate()` rejects concurrent users via `busy`, selects the mux state from `args[1]`, and stores the requested PHY type from `args[0]`. Init dispatches to PCIe field writes or a long USB3 register programming sequence. Power-on enables PLL, waits for `PLL_OK`, enables TX/RX, and waits for `CMU_OK_I_0`; power-off disables TX/RX and PLL. Release clears type/busy and deselects the mux.

## Dependencies
The driver depends on Linux generic PHY, regmap/regmap-field, clock provider APIs, mux consumer APIs, OF address parsing, syscon for clock-control registers, and runtime PM. Protocol IDs come from `dt-bindings/phy/phy.h`.

## Integration Points
Consumers use the OF PHY provider with two cells: PHY type and lane-function mux index. Clock consumers use the clock provider registered on this node. The `ti,serdes-clk` phandle points at the syscon register that backs the custom clock muxes. The mux controller selects the SERDES lane function before the PHY is handed to a consumer.

## Risks
The `busy` flag serializes access to a single PHY; missing release calls can leave the PHY unavailable. USB3 initialization uses many literal register writes, so register-map drift or silicon revision differences are high risk. Clock parent changes depend on all valid combinations being present in `serdes_am654_mux_table`; unsupported combinations fail with `-EINVAL`. Power-on only partially unwinds if TX/RX enable fails after PLL enable.

## Test and Build Signals
Build coverage requires the TI PHY Kconfig path that compiles this driver. Probe logs catch missing resources, mux control, clock names, and regfield allocation failures. Runtime validation signals are successful PHY init/power-on, observed PLL lock, `CMU_OK_I_0`, successful clock parent changes, and clean release/reacquire behavior by PCIe or USB3 consumers.
