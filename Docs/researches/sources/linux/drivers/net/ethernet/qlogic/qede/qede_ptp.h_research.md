# Research: sources/linux/drivers/net/ethernet/qlogic/qede/qede_ptp.h

## Purpose

`qede_ptp.h` declares the QEDE PTP and hardware timestamping interface used by the rest of the QEDE driver. It exposes enable/disable, netdev hwtstamp get/set, ethtool timestamp-info, TX/RX timestamp routines, and a fast inline RX completion helper that decides whether a received CQE should be converted into an SKB hardware timestamp.

## Important APIs and Data Structures

- Declarations exported to other QEDE files: `qede_ptp_rx_ts()`, `qede_ptp_tx_ts()`, `qede_hwtstamp_get()`, `qede_hwtstamp_set()`, `qede_ptp_disable()`, `qede_ptp_enable()`, and `qede_ptp_get_ts_info()`.
- Inline helper: `qede_ptp_record_rx_ts(struct qede_dev *edev, union eth_rx_cqe *cqe, struct sk_buff *skb)` checks firmware parsing flags and invokes `qede_ptp_rx_ts()` when the CQE says a timestamp was recorded for a time-sync packet.
- Data structures are referenced rather than defined here: `struct qede_dev`, `struct sk_buff`, `struct net_device`, `struct kernel_hwtstamp_config`, `struct netlink_ext_ack`, `struct kernel_ethtool_ts_info`, and firmware `union eth_rx_cqe`.

## Control Flow

Most control flow is in `qede_ptp.c`; this header is the call boundary. The only executable logic is `qede_ptp_record_rx_ts()`. During RX processing, the caller passes the CQE and prepared SKB. The helper tests `PARSING_AND_ERR_FLAGS_TIMESTAMPRECORDED_SHIFT`; if set, it then tests `PARSING_AND_ERR_FLAGS_TIMESYNCPKT_SHIFT`. Timestamped time-sync packets are forwarded to `qede_ptp_rx_ts()` for hardware timestamp extraction. Timestamped non-PTP packets are logged through `DP_INFO()` and otherwise left untouched.

## Dependencies

- Linux PTP and timestamp headers provide PHC, hwtstamp, and timecounter types.
- `qede.h` provides `struct qede_dev`, logging macros, firmware parsing flag definitions, and other QEDE/QED symbols used by the inline helper.
- `qede_ptp.c` provides all declared functions.
- RX fast-path code in `qede_fp.c` depends on the inline helper after SKB metadata preparation and before GRO delivery.

## Integration Points

- `qede_main.c` wires `qede_hwtstamp_get()` and `qede_hwtstamp_set()` into `net_device_ops`, calls `qede_ptp_enable()` during PF probe, calls `qede_ptp_disable()` during removal, and uses `qede_ptp_get_ts_info()` through ethtool support elsewhere in the driver.
- `qede_fp.c` calls `qede_ptp_tx_ts()` when TX SKBs request hardware timestamps and calls `qede_ptp_record_rx_ts()` when RX CQEs indicate timestamp metadata.
- The inline helper couples firmware CQE parsing flags to Linux SKB hardware timestamp metadata through `qede_ptp_rx_ts()`.

## Risks

- The inline helper assumes a regular RX CQE layout (`cqe->fast_path_regular.pars_flags.flags`). It must only be called in contexts where that CQE interpretation is valid.
- Timestamp flags are firmware-provided bit positions; incorrect flag definitions in included headers would silently skip timestamps or invoke timestamp reads for the wrong packets.
- Because this is inline in the fast path, added work or logging could affect RX performance.
- The header directly includes `qede.h`, so dependency cycles or symbol visibility changes can affect many QEDE translation units.

## Test and Build Signals

- Build signals include successful compilation of `qede_fp.c`, `qede_main.c`, and `qede_ptp.c` with this header included.
- Runtime signals include RX PTP packets receiving timestamps only when CQEs have both timestamp-recorded and time-sync flags, while non-PTP timestamp records produce informational logs.
- Regression checks should cover building with PTP support, RX traffic with and without timestamp flags, and ensuring non-PTP RX packets are not passed to `qede_ptp_rx_ts()`.
