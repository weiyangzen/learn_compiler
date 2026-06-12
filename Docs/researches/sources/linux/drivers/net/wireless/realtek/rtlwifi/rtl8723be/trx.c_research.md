# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/trx.c

## Purpose
This file implements RTL8723BE PCI TX/RX descriptor handling. It maps Linux/mac80211 frames to firmware queues, fills TX and command descriptors, parses RX descriptors, translates PHY status into rtlwifi/mac80211 RX status, exposes generic descriptor get/set hooks, and triggers PCIe TX polling.

## Important APIs/Data Structures
- Public functions: `rtl8723be_tx_fill_desc`, `rtl8723be_tx_fill_cmddesc`, `rtl8723be_rx_query_desc`, `rtl8723be_set_desc`, `rtl8723be_get_desc`, `rtl8723be_is_tx_desc_closed`, and `rtl8723be_tx_polling`.
- Internal helpers map hardware queues to firmware queue selectors, parse RX PHY status, translate signal quality/RSSI, and write early-mode aggregation headers.
- Uses descriptor accessors and structs from `trx.h`, plus `struct rtl_stats`, `struct ieee80211_rx_status`, `struct rtl_tcb_desc`, and skb control metadata.
- Uses DMA mapping through the PCI device for TX buffers.

## Control Flow
TX fill first derives bandwidth/short-GI state, computes the rtlwifi TCB descriptor, optionally reserves early-mode header space, DMA maps the skb, clears the descriptor, then fills rate, sequence, RTS/CTS, aggregation, bandwidth, security, queue, fallback, MAC ID, buffer address, and segment bits. Command descriptor fill is a simpler one-rate, one-buffer path with OWN set. RX query reads descriptor fields into `rtl_stats`, sets mac80211 status fields, handles decrypt flags and robust management frames, maps hardware rates, optionally parses PHY status, and records TX-report MAC ID validity. Descriptor get/set functions provide generic rtlwifi hooks for OWN, buffer address, packet length, EOR, and next descriptor address. TX polling writes `REG_PCIE_CTRL_REG` with queue-specific bits.

## Dependencies
- Includes rtlwifi core, PCI, base, stats, local register/PHY/TRX/LED/DM/FW headers.
- Depends on descriptor bitfield helpers from `trx.h`.
- Uses mac80211 helpers for frame type, addresses, HT capabilities, robust management detection, and RX status fields.
- Requires DMA mapping and PCI ring structures from rtlwifi PCI support.

## Integration Points
- `rtl8723be/sw.c` installs these functions in `rtl8723be_hal_ops`.
- TX descriptors are consumed by RTL8723BE PCI DMA hardware after rtlwifi core queues frames.
- RX descriptors are produced by hardware and translated for mac80211 receive processing.
- PHY status translation feeds rtlwifi dynamic-management state, including CFO tails and beacon query counters.

## Risks
- DMA mapping errors return after some skb mutation if early mode pushed data; callers must tolerate failed descriptor fill.
- Descriptor offsets, bit positions, and packet length choices must exactly match hardware format.
- RX PHY parsing assumes enough driver-info bytes are present when `phystatus` is set.
- Decrypt flag correction for robust management frames is security-sensitive.
- `rtl8723be_is_tx_desc_closed` ignores its `index` argument and checks `ring->idx`, which is intentional or inherited behavior but worth preserving carefully.

## Test/Build Signals
- Build signal: descriptor helpers and HAL callback prototypes must match `trx.h` and `sw.c`.
- Runtime signal: TX queues advance after polling, RX frames report sane rates/RSSI, DMA mappings are released by higher layers, and no descriptor WARN_ONCE messages appear.
- Functional signal: association, data traffic, AMPDU, encrypted traffic, beacon/mgmt TX, and wake packet reporting exercise the main paths.
