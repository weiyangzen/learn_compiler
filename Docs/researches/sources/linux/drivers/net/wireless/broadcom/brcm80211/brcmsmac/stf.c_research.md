# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/stf.c

## Purpose
This file manages brcmsmac space-time-frequency transmission state: TX/RX chain selection, antenna encoding, single-stream mode selection, STBC policy, temperature-based chain reduction, and PHY TX antenna fields used in D11 headers and beacon/probe response updates.

## Important APIs/Data Structures
Public functions include `brcms_c_stf_attach`, `brcms_c_stf_detach`, `brcms_c_tempsense_upd`, `brcms_c_stf_ss_algo_channel_get`, `brcms_c_stf_ss_update`, `brcms_c_stf_phy_txant_upd`, `brcms_c_stf_txchain_set`, `brcms_c_stf_stbc_rx_set`, `brcms_c_stf_phy_chain_calc`, `brcms_c_stf_phytxchain_sel`, and `brcms_c_stf_d11hdrs_phyctl_txant`.

The key local table is `txcore_default`, mapping one to four spatial streams to default core bitmasks. The implementation operates on `wlc->stf`, `wlc->band`, `wlc->bandstate`, SPROM chain masks, PHY power targets, and D11 PHY TX control masks.

## Control Flow
Attach initializes per-band single-stream modes, sets STBC defaults, and enables automatic single-stream algorithm selection on STBC-capable PHYs. Chain calculation reads SPROM TX/RX chain masks, substitutes PHY defaults for invalid masks, computes stream counts, initializes txcore mappings, and applies the default spatial policy.

`brcms_c_stf_txchain_set` validates a requested chain mask against hardware, updates stream count, recalculates STBC and single-stream state, updates PHY TX antenna encoding, programs PHY chain state, and refreshes per-stream core masks. Runtime temperature updates compare active PHY chains with hardware chains and temporarily reduce or restore TX chain use. Header-generation helpers choose antenna masks based on ratespec STF mode and NPHY rules.

## Dependencies
The file depends on mac80211, brcmsmac `main.h`, D11 constants, rate helpers, PHY HAL functions, channel macros, debug helpers, SPROM chain data, and public constants from `types.h` and `pub.h`.

## Integration Points
STF state is used by PHY setup, beacon/probe response generation, transmit header construction, temperature management, and rate/STBC decision logic. It calls into BMAC to program antenna and band STF mode and into PHY HAL to query power targets and set active chains.

## Risks
Invalid chain masks can disable all usable TX paths if validation is bypassed. STBC receive support is restricted for certain NPHY revisions with one RX stream, and violating that can produce broken interoperability. Beacon/probe response updates happen when antenna maps change, so missing MAC suspend/enable sequencing can leave stale transmitted management frames. Temperature-driven chain reduction changes operating rates and must restore cleanly.

## Test/Build Signals
Compile with brcmsmac PHY and D11 dependencies. Runtime tests should cover SPROM chain defaults, forced TX chain changes, one-stream versus multi-stream antenna encoding, STBC RX rejection on restricted PHY revisions, auto SISO/CDD/STBC channel selection from power targets, beacon/probe response refresh after txcore changes, and temperature-triggered chain reduction/restoration.
