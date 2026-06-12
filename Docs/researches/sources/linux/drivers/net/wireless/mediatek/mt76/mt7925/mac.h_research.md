# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/mac.h

## Purpose
This header provides MT7925 MAC-specific constants and a helper for computing WTBL LMAC addresses. It is a small bridge between MT7925 code and shared connac3 MAC definitions.

## Important APIs and Data Structures
- `MT_WTBL_TXRX_CAP_RATE_OFFSET`, `MT_WTBL_TXRX_RATE_G2_HE`, `MT_WTBL_TXRX_RATE_G2`, and `MT_WTBL_AC0_CTT_OFFSET` define offsets used by `mac.c` when reading WTBL rate and airtime data.
- `mt7925_mac_wtbl_lmac_addr(struct mt792x_dev *dev, u16 wcid, u8 dw)` writes the WTBL group selector and returns the WTBL LMAC offset for a WLAN ID and dword.

## Control Flow
The inline helper first writes `MT_WTBLON_TOP_WDUCR` with the high WLAN ID group, then returns `MT_WTBL_LMAC_OFFS(wcid, dw)`. Callers use the returned address for subsequent register reads/writes.

## Dependencies
The header includes `../mt76_connac3_mac.h`, which supplies WTBL register macros and shared connac3 MAC definitions. It depends on `struct mt792x_dev` and mt76 register write helpers visible through included driver headers.

## Integration Points
`mac.c` uses this helper for per-station airtime counters, rate/GI fields, ACK RSSI reads, and WTBL updates. `init.c` includes this header for fixed rate table setup via MAC functions.

## Risks
- The helper has a side effect: it changes the WTBL group selector before returning an address. Concurrent WTBL access must be serialized by higher-level locking.
- Offsets are hardware-specific and must match MT7925 firmware/register documentation.
- Any future WTBL layout change affects callers that assume these constants.

## Test and Build Signals
Build signals include all MT7925 MAC users compiling with connac3 definitions. Runtime validation is indirect: correct per-station airtime, ACK RSSI, rate status, and WTBL clear behavior.
