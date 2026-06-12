# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-sun8i.c

## Purpose
This file is the Allwinner sun8i/sun50i EMAC glue driver for the stmmac framework. Unlike most DWMAC platform glue, it supplies its own MAC and DMA operation tables because the sun8i register layout differs from the standard Synopsys GMAC/DWMAC1000/DWMAC4 blocks. It also owns SoC variant syscon programming, optional PHY regulator control, internal EPHY power/reset handling, and MDIO mux switching between internal and external PHY buses.

## Important APIs/Data Structures
`struct emac_variant` records per-SoC syscon field location, internal PHY support, and TX/RX delay limits. `struct sunxi_priv_data` carries the matched variant, regulator, regmap field, EPHY clock/reset, internal-PHY state, and MDIO mux handle. The exported integration surfaces are `sun8i_dwmac_dma_ops`, `sun8i_dwmac_ops`, and `sun8i_dwmac_setup()`, which install sun8i-specific descriptor-base, interrupt, filtering, flow-control, MAC-enable, MDIO, and link register programming callbacks into `mac_device_info`.

## Control Flow
Probe collects stmmac resources, allocates private state, resolves the variant, gets optional PHY power, maps the syscon register field, parses stmmac DT configuration, sets stmmac platform flags and FIFO sizes, programs syscon mode/delays, and then calls `stmmac_pltfr_probe()`. After the core probe it resumes runtime PM long enough to reset the MAC or register the MDIO mux. Runtime init enables the regulator and powers the internal PHY if selected. Remove unwinds the mux, EPHY resources, stmmac platform state, and syscon state.

## Dependencies
The driver depends on Linux platform, OF, PM runtime, regmap, syscon, regulator, reset, clock, MDIO mux, and stmmac platform APIs. It uses local stmmac headers for `struct stmmac_priv`, operation tables, interrupt return bits, and common MAC-address helpers.

## Integration Points
Device-tree compatibles select variants for H3, V3s, A83T, R40, A64, and H6 EMACs. `plat_dat->mac_setup` redirects the stmmac core to sun8i-specific MAC/DMA ops, while `plat_dat->init` and `exit` manage board power. The MDIO mux callback reprograms syscon, powers or shuts down the internal PHY, then resets the MAC so the new PHY path is latched.

## Risks
Syscon programming is tightly coupled to DT properties: invalid delay units, missing internal PHY nodes, or unsupported `phy-mode` values fail probe. Internal PHY switching changes power and reset state at mux time, so sequencing bugs can leave the MAC latched to the previous PHY. The custom interrupt path maps some RX timeout/overflow cases to hard TX errors, so changes can affect recovery behavior. Register dump skip offsets are unusual and should be preserved unless verified against hardware.

## Test/Build Signals
Build coverage comes from enabling the `dwmac-sun8i` platform driver with stmmac and Allwinner DT support. Runtime signals include successful probe for matching compatibles, regulator and EPHY clock/reset acquisition, MDIO mux registration, link on internal and external PHY paths, ethtool register dumps, multicast/unicast filter behavior, and DMA interrupt counters under RX/TX traffic.
