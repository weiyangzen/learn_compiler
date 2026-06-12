# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-sun55i.c

## Purpose
This file is the Allwinner sun55i GMAC200 glue layer. It programs a syscon register for MII/RMII/RGMII mode and optional TX/RX delays, enables the MBUS clock and optional PHY regulator, disables SPH, sets DMA width, and delegates to stmmac.

## Important APIs/data structures
The main helper is `sun55i_gmac200_set_syscon()`, which looks up the `syscon` phandle, converts `tx-internal-delay-ps` and `rx-internal-delay-ps` to 100 ps units, validates field fit, selects interface bits, and writes `SYSCON_REG`. Probe uses standard `plat_stmmacenet_data` and `stmmac_resources`.

## Control flow
`sun55i_gmac200_probe()` gets platform resources, parses stmmac DT data, sets `STMMAC_FLAG_SPH_DISABLE` and `host_dma_width = 32`, programs syscon mode/delay, enables the `mbus` clock, enables optional `phy` regulator supply, and calls `devm_stmmac_pltfr_probe()`.

## Dependencies
Dependencies include a `syscon` phandle, optional `tx-internal-delay-ps` and `rx-internal-delay-ps`, `mbus` clock, optional `phy` regulator, and stmmac platform helpers. Binding match is `allwinner,sun55i-a523-gmac200`.

## Integration points
The driver preconfigures hardware before stmmac probe and relies on the generic stmmac platform PM ops afterward. Stmmac sees SPH disabled and 32-bit host DMA width through platform data.

## Risks
Delay properties must be multiples of 100 ps and fit the register field. RGMII modes all program internal GMII selection regardless of ID/RXID/TXID distinction; external PHY delay expectations must match board design. Syscon is written as a whole register value, so unrelated bits in the same register would be overwritten if any existed.

## Test/build signals
Build requires clock, regulator, syscon/regmap, and stmmac platform support. Runtime validation should cover MII, RMII, and RGMII variants, delay validation failures, optional PHY supply absent/present, MBUS clock failure, and normal stmmac PM behavior.
