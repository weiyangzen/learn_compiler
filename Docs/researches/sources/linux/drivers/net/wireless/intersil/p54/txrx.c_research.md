# Research: sources/linux/drivers/net/wireless/intersil/p54/txrx.c

## Purpose
This file implements common p54 transmit and receive handling shared by p54 bus transports. It maps mac80211 SKBs into firmware data/control frames, manages firmware memory addresses for queued TX frames, accounts per-queue QoS pressure, processes RX data and control notifications, reports TX status, handles EEPROM/statistics readbacks, and updates survey/radio state.

## Important APIs/Data Structures
Exported APIs are `p54_free_skb` and `p54_rx`; `p54_tx` and `p54_tx_80211` are common transmit entry points used by the driver. Key helpers include `p54_assign_address`, `p54_tx_qos_accounting_alloc/free`, `p54_find_and_unlink_skb`, `p54_rx_data`, `p54_rx_frame_sent`, `p54_rx_eeprom_readback`, `p54_rx_stats`, `p54_rx_trap`, and `p54_tx_80211_header`.

The file operates on `struct p54_common`, firmware headers such as `struct p54_hdr`, `struct p54_tx_data`, `struct p54_rx_data`, `struct p54_frame_sent`, `struct p54_statistics`, and mac80211 metadata in `struct ieee80211_tx_info` and `struct ieee80211_rx_status`. It stores p54-specific TX memory ranges in `struct p54_tx_info` through `rate_driver_data`.

## Control Flow
TX starts in `p54_tx_80211`, which derives firmware queue, AID, flags, padding, crypto fields, rates, retry layout, output power, and header length from mac80211 metadata. It accounts the selected queue, pushes p54 headers onto the SKB, records extra firmware memory needs, and queues the SKB through `p54_tx`.

`p54_tx` places SKBs on `tx_pending`; `p54_tx_pending` assigns firmware memory addresses with `p54_assign_address` and calls the bus transport `priv->tx`. Address assignment keeps `tx_queue` sorted by device memory range so later TX-done or readback handlers can free the range.

RX enters through `p54_rx`, which dispatches control frames to `p54_rx_control` and data frames to `p54_rx_data`. Data frames are validated, converted into mac80211 RX status, timestamped, trimmed to 802.11 payload, optionally run through the PS-POLL workaround, and delivered with `ieee80211_rx_irqsafe`. Control frames handle TX completion, traps, stats readback, and EEPROM readback.

## Dependencies
The file depends on mac80211, SKB queues, p54 firmware structures from `lmac.h`, common driver state from `p54.h`, endian helpers, completions, spinlocks, firmware statistics formats, and cfg80211/mac80211 channel/rate/cipher definitions.

## Integration Points
Bus drivers call `p54_rx` from their receive completion paths and call `p54_free_skb` from TX completion paths. mac80211 calls `p54_tx_80211` through p54 common ops. EEPROM and statistics commands complete through `p54_rx_eeprom_readback` and `p54_rx_stats`, waking completions owned by common configuration code.

## Risks
Firmware memory allocation is manual; mistakes in range size, alignment, or queue ordering can overwrite live TX frames. SKB control-buffer reuse for p54 private TX data must stay compatible with mac80211 metadata lifetime. Crypto handling mutates IVs and appends MIC/ICV bytes, then TX status must undo those changes correctly. Queue accounting must remain balanced across normal completion, generated frames, failures, and beacon special cases. RX timestamp and survey accumulation rely on 32-bit TSF wrap handling.

## Test/Build Signals
Build signal is successful p54 common compilation with mac80211. Runtime tests should cover data RX, control TXDONE, failed TX, no-ACK TX, WEP/TKIP/CCMP transmit, beacon and probe response handling, queue stop/wake behavior, EEPROM readback completion, statistics/survey updates, trap handling for beacon loss and rfkill, and memory pressure that forces `p54_assign_address` to return busy or no-space.
