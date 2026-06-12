# Research: sources/linux/drivers/net/ethernet/arc/emac_rockchip.c

## Purpose
This file is the Rockchip-specific glue layer for the ARC EMAC core. It allocates the netdev private data, configures Rockchip GRF bits for RMII mode and speed, manages clocks/regulator resources, and delegates the common MAC setup to `arc_emac_probe()`.

## Important APIs/Data Structures
- `struct emac_rockchip_soc_data` describes GRF register offsets, mode/speed bit offsets, and whether a divided MAC clock is needed.
- `struct rockchip_priv_data` embeds `struct arc_emac_priv` and adds GRF, regulator, and Rockchip clock handles.
- `emac_rockchip_set_mac_speed()` is the ARC EMAC speed callback and writes the GRF speed bit for 10/100 Mbps.
- `emac_rockchip_probe()` and `emac_rockchip_remove()` implement the platform driver lifecycle.

## Control Flow
Probe requires a device tree node, allocates an Ethernet device, records the ARC driver name and speed callback, validates that `phy-mode` is RMII, obtains the GRF regmap, host clock, reference clock, optional PHY regulator, and optional `macclk`. It programs initial 100 Mbps RMII GRF state, sets reference clock to 50 MHz, sets `macclk` to 25 MHz on RK3036-like SoCs, then calls `arc_emac_probe(ndev, interface)`. Remove calls `arc_emac_remove()`, disables resources in reverse order, and frees the netdev.

## Dependencies
The file uses the ARC EMAC core through `emac.h`, Linux platform driver APIs, OF match data, `of_get_phy_mode()`, syscon/regmap GRF access, common clock framework, and regulator framework.

## Integration Points
Device tree compatibles are `rockchip,rk3036-emac`, `rockchip,rk3066-emac`, and `rockchip,rk3188-emac`. The ARC EMAC core uses the embedded `arc_emac_priv`; link changes call back into `emac_rockchip_set_mac_speed()` to keep SoC GRF speed selection synchronized.

## Risks
Only RMII is accepted, so bad DT `phy-mode` values fail probe. GRF writes are required for correct pin/MAC behavior; missing `rockchip,grf` is fatal. Error unwinding is resource-sensitive because clocks and regulator are enabled before `arc_emac_probe()`.

## Test/Build Signals
Build requires Rockchip platform support, common clocks, syscon/regmap, and the ARC EMAC core. Runtime signals include successful clock rate changes to 50 MHz/25 MHz, GRF writes without errors, and the ARC EMAC netdev registering after this glue probe.
