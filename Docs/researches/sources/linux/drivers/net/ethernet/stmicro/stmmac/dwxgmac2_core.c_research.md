# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwxgmac2_core.c

## Purpose
This file implements MAC-side support for XGMAC2 and XLGMAC cores. It configures core MAC state, queue routing, MTL algorithms, multicast/unicast filters, flow control, wake, EEE/LPI, RSS, safety features, flexible RX parser, PTP/PPS helpers, L3/L4 filters, ARP offload, and the exported `stmmac_ops` tables.

## Important APIs/Data Structures
- `dwxgmac210_ops` is the main XGMAC operation table used by `hwif.c`.
- `dwxlgmac2_ops` reuses most XGMAC logic but overrides RX queue enable programming for XLGMAC.
- `dwxgmac2_setup()` and `dwxlgmac2_setup()` initialize `struct mac_device_info` link capabilities, MDIO register layout, filter sizes, and speed masks.
- `struct dwxgmac3_error_desc` maps safety interrupt bits to names and details for MAC, MTL, DMA, and DMA DPP error counters.
- Flexible RX parser functions operate on `struct stmmac_tc_entry`.

## Control Flow
- Setup starts when `stmmac_hwif_init()` selects an XGMAC/XLGMAC entry and calls the matching setup routine.
- Core initialization sets jumbo receive limits, default RX/TX config bits, and default MAC interrupts.
- Queue programming functions update RX queue enable bits, priority maps, routing registers, MTL scheduling algorithms, queue weights, DMA mappings, CBS, and FPE TC-to-queue mappings.
- Filtering paths program packet filter bits, hash tables, MAC address registers, RSS key/table indirect accesses, L3/L4 indirect filter windows, and ARP offload registers.
- Safety paths enable ECC/parity/timeout interrupts, decode interrupt status, log errors, clear status registers, and expose counter dump entries.
- RX parser configuration temporarily disables RX, writes parser table entries through the indirect access registers, enables the parser, and restores RX state.

## Dependencies
- Includes `stmmac.h`, `stmmac_fpe.h`, `stmmac_ptp.h`, `stmmac_vlan.h`, `dwxlgmac2.h`, and `dwxgmac2.h`.
- Uses kernel CRC, bit reversal, and polling helpers for multicast hashes and indirect hardware transactions.
- Depends on STMMAC shared structures such as `stmmac_priv`, `mac_device_info`, `stmmac_rss`, `stmmac_tc_entry`, and safety stats.

## Integration Points
- Called through `stmmac_*` callback macros in `hwif.h`.
- `stmmac_ethtool.c` reaches RSS, timestamp, L3/L4 filters, and safety dump behavior through these callbacks.
- `stmmac_fpe.c` relies on `dwxgmac3_fpe_map_preemption_class()` being published in the MAC ops table.
- VLAN support is paired through `dwxgmac210_vlan_ops`/`dwxlgmac2_vlan_ops` selected by `hwif.c`, although implemented outside this file.

## Risks
- Most functions perform unlocked register read-modify-write; interrupt enable updates use `irq_ctrl_lock`, but other paths depend on higher-level serialization.
- RX parser reconfiguration disables RX and must restore the previous RX configuration even on errors.
- RSS and L3/L4 filter indirect accesses depend on polling the busy bit; timeout handling is essential to avoid stale hardware programming.
- Multicast filter programming depends on `mcast_bits_log2`; unsupported values are silently ignored in `dwxgmac2_set_mchash()`.
- Safety error arrays must remain aligned with hardware bit positions and `struct stmmac_safety_stats` layout.

## Test/Build Signals
- XGMAC and XLGMAC builds should resolve both exported ops and setup functions.
- Runtime checks include link speed selection, multicast/unicast filtering, RSS table writes, ethtool safety counters, PMT wake, EEE state changes, TC offload parser programming, and PTP PPS setup.
- Error paths can be exercised by forcing indirect access timeouts or unsupported LPI timer mode.
