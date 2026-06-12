# Research: sources/linux/drivers/pmdomain/imx/imx93-pd.c

## Purpose
This file implements simple i.MX93 SRC slice power domains. It controls one MMIO slice by toggling software power-down bits, polling function status bits, managing slice clocks, and registering a simple generic PM-domain provider for each slice node.

## Important APIs/Data Structures
`struct imx93_power_domain` embeds `struct generic_pm_domain` and stores device pointer, MMIO base, bulk clocks, and clock count. Hardware constants describe `MIX_SLICE_SW_CTRL_OFF`, `MIX_FUNC_STAT_OFF`, and status/control bits for power switch, reset, isolation, and SSAR state.

The core callbacks are `imx93_pd_on`, `imx93_pd_off`, `imx93_pd_probe`, and `imx93_pd_remove`.

## Control Flow
Probe allocates the domain, maps the MMIO resource, gets all clocks, names the genpd from the device name, assigns power callbacks, reads the isolation status to determine whether hardware starts off, enables clocks if the domain is initially on, initializes genpd with that state, stores driver data, and registers a simple OF provider.

Power-on enables clocks, clears `SLICE_SW_CTRL_PDN_SOFT_MASK`, and polls until `FUNC_STAT_SSAR_STAT_MASK` clears. Power-off sets the software power-down bit, polls until `FUNC_STAT_PSW_STAT_MASK` is set, then disables clocks. Remove unregisters the provider and removes the genpd.

## Dependencies
The driver depends on platform MMIO resources, clock bulk APIs, readl/writel polling, generic PM domains, OF provider registration, modules, and the `fsl,imx93-src-slice` compatible. The Makefile builds it under `CONFIG_SOC_IMX9`.

## Integration Points
Each SRC slice node becomes a simple PM-domain provider. Other i.MX93 drivers, including block controllers and peripheral devices, can reference these domains through device-tree `power-domains`.

## Risks
If the domain is initially on, probe enables clocks before genpd registration and relies on later PM-domain operations to balance them. Power-on timeout returns without disabling clocks in the displayed code, so failures can leave clocks prepared. Status-bit interpretation is hardware-specific and wrong initial `init_off` detection can desynchronize genpd state from hardware.

## Test/Build Signals
Build on `SOC_IMX9` with clock and generic PM-domain support. Runtime tests should cover initially on and initially isolated slices, timeout behavior in both poll loops, provider attach by consumers, remove path after consumers detach, and clock enable/disable balance across repeated power cycles.
