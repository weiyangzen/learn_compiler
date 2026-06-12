# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth-dcb.c

## Purpose
This file implements DPAA2 Ethernet DCBNL operations for IEEE Priority Flow Control configuration and capability reporting.

## Important APIs/Data Structures
- `dpaa2_eth_dcbnl_ieee_getpfc()` returns stored PFC state when link options include `DPNI_LINK_OPT_PFC_PAUSE`.
- `dpaa2_eth_set_pfc_cn()` programs DPNI RX queue congestion notifications per traffic class.
- `dpaa2_eth_dcbnl_ieee_setpfc()` updates DPNI link PFC pause options, congestion thresholds, local PFC state, and RX taildrop.
- `dpaa2_eth_dcbnl_getdcbx()`, `setdcbx()`, and `getcap()` expose DCBX mode and PFC capability.
- `dpaa2_eth_dcbnl_ops` is the exported DCBNL operation table.

## Control Flow
Get PFC copies cached state if PFC pause is active. Set PFC rejects unsupported MBC/delay fields, exits early for unchanged masks, warns if general pause support is missing, updates the DPNI link configuration to add or remove PFC pause, configures congestion notification thresholds for enabled priorities, stores the new PFC state, toggles `pfc_enabled`, and updates RX taildrop policy.

## Dependencies
The file depends on `dpaa2-eth.h` for `dpaa2_eth_priv`, DPNI link and congestion APIs, traffic-class helpers, pause helpers, threshold macros, and `dpaa2_eth_set_rx_taildrop()`. It also depends on kernel DCBNL and IEEE PFC structures.

## Integration Points
The main DPAA2 Ethernet driver assigns `dpaa2_eth_dcbnl_ops` to the netdev when DCB support is built. The DPNI management complex API applies link and congestion behavior to hardware queues.

## Risks
- PFC configuration may be accepted even when general pause is not enabled; the code warns but stores state.
- `setdcbx()` rejects any mode change by returning `1`, so external DCBX management expectations must match this limited support.
- Capability reporting for PFC traffic classes uses `1 << (tc_count - 1)`, which must match DCBNL's expected encoding.

## Test/Build Signals
Build requires `CONFIG_FSL_DPAA2_ETH_DCB` and `DCB`. Runtime signals include `dcb` tool PFC get/set behavior, DPNI congestion-notification success, warnings when pause is missing, and taildrop changes matching PFC enablement.
