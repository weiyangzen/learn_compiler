# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-eic7700.c

## Purpose
This file is the ESWIN EIC7700 QoS Ethernet glue driver for STMMAC. It parses EIC7700-specific syscon offsets and clock-delay properties, programs HSP CSR registers, and delegates datapath operation to the common STMMAC platform layer.

## Important APIs/Data Structures
`struct eic7700_qos_priv` stores the common `plat_stmmacenet_data`, HSP regmap, syscon offsets, optional TXD/RXD offsets, and packed clock-delay parameters. The main callbacks are `eic7700_clks_config`, `eic7700_dwmac_init`, `eic7700_dwmac_exit`, suspend/resume wrappers, and `eic7700_dwmac_probe`.

## Control Flow
Probe gathers STMMAC resources, parses common DT configuration, allocates private state, requires `rx-internal-delay-ps` and `tx-internal-delay-ps`, validates both as 20 ps multiples within range, packs them into delay fields, resolves the `eswin,hsp-sp-csr` syscon and indexed offsets, prepares optional clock descriptors for `tx`, `axi`, and `cfg`, installs clock, init, exit, suspend, and resume callbacks in `plat_dat`, then calls `devm_stmmac_pltfr_probe`. Init enables clocks, sets PHY interface/TX clock selection bits, writes AXI low-power request, clears optional TXD/RXD registers, and writes the delay register.

## Dependencies
The file depends on OF properties, syscon/regmap, optional bulk clocks, runtime PM force suspend/resume, and STMMAC platform helpers.

## Integration Points
The compatible string is `eswin,eic7700-qos-eth`. DT integration is strict: `eswin,hsp-sp-csr` must include the regmap phandle plus required offsets, and both internal delay properties are mandatory.

## Risks
The source contains a duplicated `if (ret)` near `eth_clk_offset` parsing, which is a code-quality/build signal. Missing delay properties fail probe rather than using defaults. Optional TXD/RXD offsets are silently skipped if absent. Regmap writes in init are not all checked, so later failures can be hidden. Delay values are quantized to 20 ps and capped at 2540 ps.

## Test/Build Signals
Build with `CONFIG_DWMAC_EIC7700`. Runtime tests should cover valid delay values, non-multiple and out-of-range delays, missing required syscon indices, optional TXD/RXD indices, clock enable failure unwind, suspend/resume, and successful STMMAC registration.
