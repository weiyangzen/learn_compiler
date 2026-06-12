# Research: sources/linux/drivers/net/ethernet/google/gve/gve_desc_dqo.h

## Purpose

This header defines the DQO descriptor ABI for transmit descriptors, transmit completions, receive buffer descriptors, and receive completion descriptors. It also defines DQO-specific limits for TX header size, TSO MSS, TX descriptor spacing, receive buffer posting threshold, and completion type values.

## Important APIs and Data Structures

- `struct gve_tx_pkt_desc_dqo`: 16-byte packet data descriptor with buffer address, descriptor type, end-of-packet bit, checksum offload flag, report-event bit, completion tag, and buffer size.
- `struct gve_tx_tso_context_desc_dqo`: 16-byte TSO context descriptor carrying payload length, MSS, header length, and flexible metadata fields.
- `struct gve_tx_general_context_desc_dqo`: 16-byte general metadata context descriptor.
- `struct gve_tx_metadata_dqo`: 12-byte logical metadata payload with version, path hash, and rehash event.
- `struct gve_tx_compl_desc`: 8-byte TX completion descriptor with queue ID, completion type, generation bit, and either TX head or completion tag.
- `struct gve_rx_desc_dqo`: 32-byte descriptor used by software to post receive buffers and optional header buffers.
- `struct gve_rx_compl_desc_dqo`: 32-byte hardware completion descriptor describing packet type, errors, length, generation, header-split/RSC state, checksum state, buffer ID, RSS hash, and timestamp bits.
- Constants such as `GVE_TX_PKT_DESC_DTYPE_DQO`, `GVE_TX_MAX_BUF_SIZE_DQO`, `GVE_TX_MAX_DATA_DESCS`, `GVE_TX_MIN_RE_INTERVAL`, completion type macros, `GVE_ALT_MISS_COMPL_BIT`, and `GVE_RX_BUF_THRESH_DQO`.

## Control Flow

This header has no executable flow beyond compile-time assertions, but it defines the state machine consumed by DQO TX/RX code. TX producers set descriptor type fields, completion tags, end-of-packet markers, report-event markers, TSO context fields, and metadata context payloads. TX completion processing reads generation/type fields and interprets either descriptor-completion heads or packet-completion tags. RX posting fills `gve_rx_desc_dqo` with a buffer ID and DMA addresses. RX polling checks `generation`, validates `buf_id`, handles packet errors and header split flags, derives checksum/hash/timestamp status, and advances completion/buffer queue indices.

## Dependencies

The header requires little-endian bitfields and explicitly errors out when `__LITTLE_ENDIAN_BITFIELD` is unavailable. It relies on Linux endian types, `BIT()`, packed layout, and `static_assert`. Its packet type values are meaningful only with the DQO packet-type map queried elsewhere.

## Integration Points

`gve_dqo.h` declares datapath functions that consume these descriptors. `gve_rx_dqo.c` directly posts `gve_rx_desc_dqo` entries, polls `gve_rx_compl_desc_dqo`, uses `GVE_RX_BUF_THRESH_DQO`, and interprets timestamp/checksum/RSC/header-split bits. The DQO TX implementation is outside this listed subset, but `gve_main.c` and `gve_ethtool.c` call DQO TX hooks declared in `gve_dqo.h`, so these structures are part of that queue-format contract.

## Risks

The bitfield layout is compiler and endian sensitive; the explicit little-endian guard reduces but does not eliminate ABI risk. Any size drift breaks hardware communication, and static assertions cover the visible structures. Several fields are reserved or "should be zero"; failing to clear them may produce device-side rejection. Completion generation-bit handling requires exact ring wrap semantics. Timestamp expansion in RX depends on the 32-bit timestamp field in this descriptor, so stale clock calibration can produce bad hardware timestamps.

## Test and Build Signals

Build signals include `static_assert` success for all descriptor sizes and the little-endian bitfield guard. Runtime validation should exercise DQO TX/RX queue creation, descriptor completions, packet completions, RX buffer posting, checksum offload, RSS hash, header split, RSC, and hardware timestamp reception.
