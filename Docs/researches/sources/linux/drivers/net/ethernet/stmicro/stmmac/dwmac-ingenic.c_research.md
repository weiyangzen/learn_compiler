# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-ingenic.c

## Purpose
This file provides Ingenic SoC-specific DWMAC glue for STMMAC. It programs a MAC PHY control syscon register for interface mode and optional RGMII clock delays.

## Important APIs/Data Structures
`enum ingenic_mac_version` identifies supported SoC families. `struct ingenic_mac` stores SoC info, STMMAC platform data, device, syscon regmap, and RX/TX delay settings. `struct ingenic_soc_info` provides a register mask, mode-setting callback, and valid PHY interface bitmap. Per-SoC callbacks include `jz4775_mac_set_mode`, `x1000_mac_set_mode`, `x1600_mac_set_mode`, `x1830_mac_set_mode`, and `x2000_mac_set_mode`.

## Control Flow
Probe gathers STMMAC resources, parses common DT configuration, allocates private data, obtains match data, resolves the `mode-reg` syscon, parses optional TX/RX delay properties, installs `ingenic_set_phy_intf_sel` into platform data, and delegates to `devm_stmmac_pltfr_probe`. The interface-selection callback validates the requested hardware encoding and invokes the SoC-specific syscon update.

## Dependencies
The file depends on OF matching, syscon/regmap, PHY interface encodings from STMMAC common definitions, and common STMMAC platform helpers.

## Integration Points
Compatible strings cover `ingenic,jz4775-mac`, `ingenic,x1000-mac`, `ingenic,x1600-mac`, `ingenic,x1830-mac`, and `ingenic,x2000-mac`. Common STMMAC code calls `set_phy_intf_sel` during MAC setup.

## Risks
Delay parsing accepts picosecond values but stores nanosecond-scaled values before x2000 conversion, making unit assumptions critical. Only x2000 uses delay settings. Valid PHY modes differ per SoC and invalid requests fail late through the callback. The syscon register offset is hardcoded as zero after resolving `mode-reg`.

## Test/Build Signals
Build with `CONFIG_DWMAC_INGENIC`. Runtime tests should probe every compatible, validate accepted/rejected PHY modes, parse boundary delay values, verify x2000 RGMII delay register encoding, and ensure common STMMAC probe succeeds with the mode-reg syscon.
