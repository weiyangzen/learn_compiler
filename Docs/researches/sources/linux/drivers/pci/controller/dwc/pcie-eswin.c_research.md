# Research: sources/linux/drivers/pci/controller/dwc/pcie-eswin.c

## Purpose
This file implements the ESWIN EIC7700 DesignWare PCIe Root Complex driver. It wraps DWC host initialization with ESWIN ELBI programming, clock/reset sequencing, per-port PERST handling, Root Port VID/DID correction, and a workaround for platforms that cannot complete the L2/L3 Ready handshake.

## Important APIs/data structures
`struct eswin_pcie` embeds `struct dw_pcie`, tracks bulk clocks, two named resets (`pwr`, `dbi`), a list of parsed Root Ports, and SoC data. `struct eswin_pcie_port` stores each Root Port's PERST reset and lane count. `struct eswin_pcie_data` currently carries `skip_l23`. Key callbacks are `eswin_pcie_host_init()`, `eswin_pcie_host_deinit()`, `eswin_pcie_pme_turn_off()`, `eswin_pcie_start_link()`, and `eswin_pcie_link_up()`.

## Control flow
Probe allocates state, fetches all clocks and reset controls, parses child port nodes for PERST and `num-lanes`, enables runtime PM, and calls `dw_pcie_host_init()`. Host init enables clocks, deasserts controller/DBI resets, programs Root Port device type, cycles each port PERST, releases PHY hold reset, polls for the auxiliary-clock switch to complete, and writes ESWIN vendor/device IDs through DBI read-only override.

Link start sets the ELBI LTSSM enable bit. Link-up checks the PCI Express capability Link Status DLLLA bit. Deinit asserts per-port PERST and controller resets, then disables clocks.

## Dependencies
The driver depends on DWC host APIs, Linux reset controls, bulk clocks, runtime PM, DT child-node parsing, PCI config constants, bitfield helpers, and ELBI MMIO from common DWC resource discovery.

## Integration points
The only match data is `eswin,eic7700-pcie`. It uses `dw_pcie_host_ops` for host lifecycle and `dw_pcie_ops` for link start/status. Root Port child nodes provide PERST reset lines and optional lane count before DWC generic parsing runs.

## Risks
The code assumes ESWIN supports only one Root Port-style lane setting well enough to copy `num-lanes` into the global DWC structure. Error paths release parsed PERST resets and remove list entries, so future changes must preserve cleanup ordering. `skip_l23_ready` is set during PME turn-off because the SoC lacks L2/L3 low-power link-state support.

## Test/build signals
Build signals include `builtin_platform_driver(eswin_pcie_driver)` and module metadata. Runtime signals include successful clock/reset deassertion, no timeout waiting for `PM_SEL_AUX_CLK`, correct ESWIN VID:DID visible on the Root Port, link training via LTSSM, and suspend/resume through DWC noirq helpers.
