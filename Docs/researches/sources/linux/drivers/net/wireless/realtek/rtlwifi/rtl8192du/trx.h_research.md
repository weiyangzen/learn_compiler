# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192du/trx.h

## Purpose
This header defines RTL8192DU USB TX queue/page constants, a few descriptor bit setters, and public TX/endpoint function prototypes. It is the local contract between `trx.c` and the rtlwifi USB/HAL registration code.

## Important APIs/Data Structures
- Queue selection bits: `TX_SELE_HQ`, `TX_SELE_LQ`, and `TX_SELE_NQ`.
- Page allocation constants for normal, WMM, and dual-MAC modes.
- Inline setters: `set_tx_desc_bmc()`, `set_tx_desc_agg_break()`, and `set_tx_desc_tx_desc_checksum()`.
- Public prototypes include TX descriptor fill, endpoint mapping, mac80211-to-hardware queue mapping, aggregation handling, cleanup, and post-TX handling.

## Control Flow
The header's only executable code is inline descriptor bit replacement. These helpers write specific little-endian descriptor bits and are called by `trx.c` during descriptor construction.

## Dependencies
- Uses `BIT`, `GENMASK`, `__le32`, and `le32p_replace_bits` from Linux/rtlwifi include context.
- Function prototypes depend on mac80211, USB URB, skb, and rtlwifi `struct rtl_tcb_desc` types being available to includers.

## Integration Points
- Included by `trx.c` for constants and inline setters.
- Included by `sw.c` so USB interface configuration can reference TX hooks.
- Constants are expected to align with hardware queue/page programming elsewhere in RTL8192DU initialization.

## Risks
- Inline setters are bit-position contracts with the hardware descriptor; errors affect every TX packet.
- Header does not include type-provider headers, so include order remains important.
- Page constants are not self-validating; mismatches with hardware init code can create queue starvation or TX stalls.

## Test/Build Signals
- Compile-time signal: all types and descriptor helpers must be visible where included.
- Runtime signals include descriptor checksum acceptance by hardware and correct routing of BE/BK/VI/VO/MGT/BCN queues.
