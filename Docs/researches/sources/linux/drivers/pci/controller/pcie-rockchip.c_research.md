# Research: sources/linux/drivers/pci/controller/pcie-rockchip.c

## Purpose
This file contains common Rockchip AXI PCIe helper code shared by the host and endpoint drivers. It parses common device-tree resources, sequences resets/PHYs/clocks, initializes the controller in RC or EP mode, and programs the root-complex configuration-access outbound region.

## Important APIs/Data Structures
The exported helper APIs are `rockchip_pcie_parse_dt()`, `rockchip_pcie_init_port()`, `rockchip_pcie_get_phys()`, `rockchip_pcie_deinit_phys()`, `rockchip_pcie_enable_clocks()`, `rockchip_pcie_disable_clocks()`, and `rockchip_pcie_cfg_configuration_accesses()`. All operate on the shared `struct rockchip_pcie` defined in `pcie-rockchip.h`.

## Control Flow
`rockchip_pcie_parse_dt()` maps either `axi-base` for root-complex mode or records `mem-base` for endpoint mode, maps `apb-base`, loads PHYs, validates lane count and max link speed, obtains PM/core resets, PERST/reset GPIO, and all clocks. `rockchip_pcie_init_port()` asserts resets, initializes PHYs, deasserts PM resets, configures generation/lane/mode bits, powers PHYs, waits for PHY PLL lock, and deasserts core resets. Clock helpers are thin wrappers around bulk prepare/enable. Configuration access setup programs region 0 as Type 0 or Type 1 config cycles.

## Dependencies
Dependencies include `pcie-rockchip.h`, Linux clocks, GPIO, PHY, resets, OF PCI max-link-speed parsing, platform resources, and PCI config resource mapping.

## Integration Points
`pcie-rockchip-host.c` calls these helpers with `is_rc = true`; `pcie-rockchip-ep.c` calls them with `is_rc = false`. The common parser establishes the hardware object expected by both modes, while `rockchip_pcie_cfg_configuration_accesses()` is used by host config reads/writes.

## Risks
The parser can call `rockchip_pcie_get_phys()` and endpoint resource setup also calls it, so changes must avoid duplicate assumptions about PHY ownership. The deprecated legacy single-PHY model remains supported and changes lane-map behavior. Reset ordering is hardware-sensitive, especially the core reset deassert sequence noted in the header. Fixed PHY PLL timeout may fail on slow hardware.

## Test/Build Signals
Build should produce common symbols used by host and endpoint objects. Runtime validation appears through successful DT resource acquisition, PHY PLL lock, clock enable, and subsequent host or endpoint probe success. Test both legacy and per-lane PHY descriptions, RC/EP compatible modes, link speed limits, and reset/clock probe deferral.
