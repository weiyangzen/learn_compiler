# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/scb.h

## Purpose
This header defines the brcmsmac station control block structures and AMPDU per-station state used for peer-specific sequencing, duplicate detection, and aggregation bookkeeping.

## Important APIs/Data Structures
`struct scb_ampdu_tid_ini` stores per-sequence retry counts for one TID with a window size of `AMPDU_TX_BA_MAX_WSIZE`. `struct scb_ampdu` stores AMPDU limits (`max_pdu`, `release`, `max_rx_ampdu_bytes`) and per-priority initiator arrays. `struct scb` stores a magic value, capability flags, per-priority received sequence control, software transmit sequence numbers, and embedded AMPDU state.

Important flags include `SCB_WMECAP`, `SCB_HTCAP`, `SCB_IS40`, and `SCB_STBCCAP`.

## Control Flow
The header has no executable flow. Runtime code allocates or embeds `struct scb`, sets flags based on peer capabilities, updates `seqctl` for duplicate detection, advances `seqnum` per priority, and updates AMPDU retry/window state during aggregation.

## Dependencies
It includes Ethernet address support, Broadcom queue utilities, shared priority definitions from `defs.h`, and brcmsmac forward declarations from `types.h`.

## Integration Points
mac80211 station handling, AMPDU TX/RX code, rate/STF decisions, and packet sequencing paths consume this state. The global AMPDU pointer in `struct brcms_pub` and station-specific `struct scb` data are part of the aggregation integration.

## Risks
The retry array is sized to the maximum BA window; any code indexing it must use sequence modulo logic consistently. Capability flags drive HT/STBC/40 MHz behavior and must be synchronized with peer association data. `SCB_MAGIC` is only useful if allocation and validation paths actually check it.

## Test/Build Signals
Build AMPDU and station-management code that includes this header. Runtime tests should cover per-TID sequence tracking, duplicate suppression, AMPDU retry accounting across a 64-entry window, and peer capability changes affecting HT, 40 MHz, WME, and STBC behavior.
