# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-ipq806x.c

## Purpose
This file is the Qualcomm Atheros IPQ806x GMAC glue driver for the shared stmmac Ethernet core. It programs NSS common and QSGMII CSR registers so IPQ806x GMAC instances can run in RGMII or SGMII mode, configures per-speed clock dividers, enables PTP and MAC clocks, and then delegates packet datapath setup to `stmmac_dvr_probe()`.

## Important APIs/data structures
The main private state is `struct ipq806x_gmac`, which stores the platform device, NSS common regmap, QSGMII CSR regmap, GMAC id, core clock, and PHY interface mode. Key callbacks are `ipq806x_gmac_set_clk_tx_rate()` and the helpers behind it: `get_clk_div_rgmii()`, `get_clk_div_sgmii()`, and `ipq806x_gmac_set_speed()`. SGMII setup is split between `ipq806x_gmac_configure_qsgmii_params()` and `ipq806x_gmac_configure_qsgmii_pcs_speed()`.

## Control flow
`ipq806x_gmac_probe()` obtains stmmac resources, parses DT into `plat_stmmacenet_data`, allocates private state, and calls `ipq806x_gmac_of_parse()`. Probe validates `qcom,id`, forces the stmmac core clock to 266 MHz, looks up the NSS and QSGMII syscon regmaps, resets QSGMII calibration state, programs GMAC control/clock-source/clock-gate registers according to the selected interface, optionally configures QSGMII electrical parameters and fixed-link speed forcing, fills stmmac platform fields, and calls `stmmac_dvr_probe()`.

## Dependencies
The driver depends on platform resources parsed by `stmmac_get_platform_resources()`, DT stmmac parsing, `qcom,id`, `qcom,nss-common`, `qcom,qsgmii-csr`, and the `stmmaceth` clock. It uses Linux regmap/syscon APIs, PHY interface helpers, fixed-link OF helpers, and SoC revision matching through `soc_device_match()`.

## Integration points
The stmmac integration surface is `plat_dat->core_type = DWMAC_CORE_GMAC`, `bsp_priv`, `set_clk_tx_rate`, multicast filter count, and FIFO sizes. Runtime link-speed changes flow from the stmmac core into `ipq806x_gmac_set_clk_tx_rate()`, which updates NSS clock gates and dividers. Platform binding is `qcom,ipq806x-gmac`.

## Risks
The hardware register programming is sensitive to GMAC id; GMAC0 is explicitly invalid for SGMII. Missing or wrong syscon phandles prevent probe. Fixed-link SGMII speed forcing only handles 10/100/1000 and assumes the fixed-link child has a valid `speed`. The code does not check all regmap read/write return values, so register bus failures may be silent after probe-time validation.

## Test/build signals
Build coverage requires the stmmac platform code, regmap/syscon, clock, OF, and SoC bus support. Useful runtime signals are probe errors for missing `qcom,id`, missing syscon nodes, unsupported PHY mode, and invalid SGMII speed. Functional validation should cover RGMII and SGMII links at 10/100/1000, fixed-link SGMII ports, and PTP clock availability.
