# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-imx.c

## Purpose
This file implements NXP i.MX8/i.MX9 EQOS DWMAC glue for STMMAC. It manages interface-mode syscon programming, TX/memory clocks, RMII/RGMII speed handling, SoC-specific reset quirks, and platform data setup.

## Important APIs/Data Structures
`struct imx_dwmac_ops` describes per-SoC flags, DMA address width, automatic TX clock behavior, reset callback, interface-mode callback, and speed-fix callback. `struct imx_priv_data` stores clocks, syscon offset, RMII clock source choice, base MMIO, ops, and STMMAC platform data. Key functions include `imx8mp_set_intf_mode`, `imx93_set_intf_mode`, `imx_dwmac_clks_config`, `imx_set_phy_intf_sel`, `imx_dwmac_fix_speed`, `imx93_dwmac_fix_speed`, `imx_dwmac_mx93_reset`, `imx_dwmac_parse_dt`, and `imx_dwmac_probe`.

## Control Flow
Probe gets common resources, allocates private data, parses common STMMAC DT configuration, obtains match data, parses i.MX-specific clocks/syscon settings, applies platform flags, enables TBS on TX queues beyond queue 0, installs interface/clock/reset callbacks, enables clocks, and calls `stmmac_pltfr_probe`. Link-speed callbacks adjust TX clock rate or, for i.MX93 fixed RGMII, temporarily disable the interface, clear MAC speed bits, and restore the interface.

## Dependencies
The file depends on OF machine compatibility checks, syscon/regmap, clocks, STMMAC platform helpers, PHY interface helpers, and MMIO polling for DMA reset.

## Integration Points
Compatible strings are `nxp,imx8mp-dwmac-eqos`, `nxp,imx8dxl-dwmac-eqos`, and `nxp,imx93-dwmac-eqos`. The glue fills `plat_stmmacenet_data` with flags, DMA width, `set_phy_intf_sel`, clock callbacks, `fix_mac_speed`, `fix_soc_reset`, and private data.

## Risks
DT requirements vary by machine compatible, especially `intf_mode` and `mem` clock. i.MX8DXL interface programming is a stub, so correctness relies on external firmware or future SCU support. Clock enable happens before common probe and must be unwound on failure. i.MX93 fixed-link speed handling directly writes MAC control and syscon bits, making ordering and readback delays important.

## Test/Build Signals
Build with `CONFIG_DWMAC_IMX8`. Runtime tests should cover each compatible, RMII external/internal clock selection, missing `tx` or `mem` clocks, missing `intf_mode`, RGMII speed changes, i.MX93 RMII reset behavior, TBS queue setup, and probe failure unwinding after clocks are enabled.
