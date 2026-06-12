# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_ptp.h

## Purpose
This header exposes the cxgb4 PTP support contract to the rest of the driver. It centralizes timestamp limits, PTP event port constants, RX filter mode values, skb timestamp flag helpers, and PTP lifecycle/configuration prototypes.

## Important APIs/Data Structures
- `MAX_PTP_FREQ_ADJ` caps frequency adjustment at 1,000,000 ppb.
- `PTP_CLOCK_MAX_ADJTIME` selects the fine-adjust versus full-adjust threshold.
- `PTP_MIN_LENGTH`, `PTP_IN_TRANSMIT_PACKET_MAXNUM`, and `PTP_EVENT_PORT` support packet classification.
- `enum ptp_rx_filter_mode` defines disabled, L2, L4, and combined timestamping modes.
- `cxgb4_xmit_with_hwtstamp()` tests `SKBTX_HW_TSTAMP`.
- `cxgb4_xmit_hwtstamp_pending()` sets `SKBTX_IN_PROGRESS`.
- Prototypes cover init/stop, TX/RX PTP detection, timestamp mode commands, RX redirection, and TX timestamp readout.

## Control Flow
The header has no standalone runtime flow. It supports callers that first test whether a transmit skb requested hardware timestamping, mark the skb as in progress, classify it as PTP, and later call into `cxgb4_ptp.c` for firmware setup or timestamp completion.

## Dependencies
The header uses `struct sk_buff`, `struct adapter`, `struct port_info`, and `struct net_device` types supplied by surrounding cxgb4 and kernel includes. It relies on skb shared-info timestamp flags from the Linux networking stack.

## Integration Points
Transmit code can use `is_ptp_enabled()` and the inline skb helpers before offloading packets. Netdev timestamp configuration code can call RX timestamping and TX type functions. Adapter probe and remove paths use `cxgb4_ptp_init()` and `cxgb4_ptp_stop()`.

## Risks
Because the inline helpers directly manipulate skb tx flags, callers must only set pending state when the hardware timestamp path actually owns completion. The fixed packet length and UDP event port constants make the classifier narrow; unsupported PTP transports need separate handling.

## Test/Build Signals
Compilation validates that all forward-declared types are visible through including translation units. Runtime coverage comes from TX hardware timestamp requests setting `SKBTX_IN_PROGRESS`, PTP RX mode changes, and adapter PTP init/stop paths.
