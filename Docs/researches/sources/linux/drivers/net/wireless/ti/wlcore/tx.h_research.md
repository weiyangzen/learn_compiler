# Research: sources/linux/drivers/net/wireless/ti/wlcore/tx.h

## Purpose
`tx.h` defines the wlcore transmit descriptor ABI, TX result ABI, queue mappings, queue-stop reasons, and public TX helper prototypes shared by `tx.c`, wlcore core code, and chip-family drivers. It is the contract between common wlcore TX logic, mac80211 queue handling, and the WiLink firmware descriptor formats.

## Important APIs/Data Structures
- TX lifetime and attribute macros encode firmware descriptor fields: packet lifetime, session counter, rate policy, dummy packet request, host encryption, EAPOL marking, completion request, and padding bits.
- `struct wl127x_tx_mem`, `struct wl128x_tx_mem`, and `struct wl18xx_tx_mem` model chip-family-specific memory-block metadata embedded in a common descriptor union.
- `struct wl1271_tx_hw_descr` is the packed host-to-firmware TX descriptor prepended to each transmitted SKB.
- `enum wl1271_tx_hw_res_status`, `struct wl1271_tx_hw_res_descr`, and `struct wl1271_tx_hw_res_if` define firmware-to-host completion status and completion-ring layout.
- `enum wlcore_queue_stop_reason` defines independent queue stop bits for watermark, firmware restart, flush, and wl18xx spare-block pressure.
- Inline helpers `wl1271_tx_get_queue()`, `wlcore_tx_get_mac80211_queue()`, and `wl1271_tx_total_queue_count()` translate queue numbering and summarize pending TX.
- Function prototypes export the TX work, completion, reset, flush, rate, HLID, dummy-packet, RX-streaming, alignment, TX-ID, and queue-state helpers.

## Control Flow
This header does not execute logic beyond inline helpers. Its definitions drive the control flow in `tx.c`: queue mappings are applied when selecting/dequeuing SKBs, descriptor field offsets are used while filling firmware descriptors, result status values are interpreted during completion, and queue stop reasons are set or cleared when flow control changes.

The forward declarations at the bottom expose TX helpers to other wlcore translation units. Two prototypes, `wl1271_free_sta()` and `wl12xx_rearm_tx_watchdog_locked()`, are declared as coming from `main.c`, allowing `tx.c` to free AP station links and arm the TX watchdog without including a broader internal header.

## Dependencies
- Depends on wlcore/mac80211 types being visible through surrounding includes, including `struct wl1271`, `struct wl12xx_vif`, `struct sk_buff`, `struct ieee80211_sta`, `enum nl80211_band`, `struct work_struct`, and access-category constants such as `CONF_TX_AC_VO`.
- Firmware ABI fields rely on fixed-width integer types, little-endian annotations, `BIT()`, and packed layout.
- `WL12XX_BUS_BLOCK_SIZE` depends on the width of `struct wl128x_tx_mem.extra_bytes` and is used by alignment logic in `tx.c`.

## Integration Points
- `tx.c` implements the non-inline functions and consumes all descriptor/status constants.
- `wlcore/main.c` calls `wl12xx_tx_get_hlid()`, `wlcore_tx_work_locked()`, and initializes `wl1271_tx_work()`.
- Lower drivers consume `struct wl1271_tx_hw_descr` in their `wlcore_ops` callbacks for block calculation, descriptor layout, checksum setup, and pre-send padding.
- mac80211 queue control uses `wlcore_tx_get_mac80211_queue()` with each VIF's `hw_queue_base`.

## Risks
- Descriptor structs are packed firmware ABIs; changing field order, size, or endianness annotations would break device communication.
- Queue mapping in `wl1271_tx_get_queue()` and `wlcore_tx_get_mac80211_queue()` must stay consistent with mac80211 queue setup and wlcore access-category constants.
- `WL12XX_BUS_BLOCK_SIZE` is bounded by a u8 padding field; increasing block sizes without changing descriptor ABI could overflow firmware padding metadata.
- Adding queue stop reasons expands bit usage in `queue_stop_reasons[]`; all stop/wake paths must clear the same bit they set.

## Test/Build Signals
- Compile signals include packed-struct layout users in `tx.c`, lower driver callbacks, and any stale prototypes after TX function changes.
- Runtime validation is indirect: successful TX, correct TX completion status, no queue-stop deadlocks, and no descriptor-related firmware errors.
- ABI-sensitive changes should be checked against wl12xx and wl18xx TX descriptor setup paths and firmware-facing bus traces when available.
