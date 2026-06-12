# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-phy-v1.c

## Purpose
This file implements the first-generation platform PHY backend for XGBE. It supports backplane KR plus either 1G KX or 2.5G KX speed sets, programs SerDes tuning registers directly, reports CL73 autonegotiation outcome, and supplies the PHY implementation callbacks used by the generic MDIO layer.

## Important APIs and Data Structures
- `struct xgbe_phy_data` stores the configured speed set and per-speed SerDes tuning arrays.
- Device properties such as `amd,serdes-blwc`, `amd,serdes-cdr-rate`, `amd,serdes-pq-skew`, `amd,serdes-tx-amp`, `amd,serdes-dfe-tap-config`, and `amd,serdes-dfe-tap-enable` override default SerDes arrays.
- Mode functions `xgbe_phy_kr_mode()`, `xgbe_phy_kx_2500_mode()`, and `xgbe_phy_kx_1000_mode()` program PCS and SerDes for each supported rate.
- `xgbe_init_function_ptrs_phy_v1()` fills `struct xgbe_phy_impl_if`.

## Control Flow
Initialization allocates PHY data, reads and validates `XGBE_SPEEDSET_PROPERTY`, loads SerDes tuning arrays from device properties or defaults, initializes supported link modes, records FEC support if available, and stores `pdata->phy_data`.

Mode changes power-cycle the PCS, assert SerDes ratechange, write speed-specific data rate, word mode, PLL, CDR, Tx amplitude, BLWC, PQ skew, and DFE values, then release ratechange and wait for RX/TX ready before resetting Rx DFE. CL73 AN outcome compares local and link-partner advertisements, resolves pause, chooses KR or KX/KX_2500, and records link partner FEC. Link status reads the latched PCS status twice.

## Dependencies
The file depends on platform firmware properties, XMDIO register access, direct RXTX/SIR SerDes register macros, Linux PHY link-mode helpers, and generic MDIO callbacks. It expects v1 platform probe to provide PHY resource mappings (`rxtx_regs`, `sir0_regs`, `sir1_regs`) and speed-set properties.

## Integration Points
- Selected by platform version data in `xgbe-platform.c` through `init_function_ptrs_phy_impl = xgbe_init_function_ptrs_phy_v1`.
- Called by `xgbe-mdio.c` for AN setup, mode changes, link status, valid-speed checks, and KR training pre/post hooks.
- Link settings exposed through ethtool derive from the supported modes set here.

## Risks
Incorrect SerDes property arrays can prevent link at one or more speeds. The direct register programming sequence is timing-sensitive and assumes the v1 hardware register map. Speed-set validation limits fixed-speed requests; ethtool fixed speeds outside the configured set will fail. KR training hooks only toggle a reset bit and rely on generic CL73 sequencing to be correct.

## Test and Build Signals
Build signals include all v1 SerDes register macros and property names resolving. Runtime validation should cover both `1000/10000` and `2500/10000` speed sets, default and firmware-provided SerDes values, fixed-speed KR/KX operation, CL73 autoneg fallback, FEC advertisement, PCS reset timeout behavior, and link status transitions.
