# Research: sources/linux/drivers/net/wireless/ath/ath9k/dynack.h

## Purpose

`dynack.h` declares the optional dynamic ACK-timeout tracking state used by ath9k. It gives the rest of the driver a stable interface for collecting transmit-status timestamps and received ACK timestamps, while compiling to no-op helpers when `CONFIG_ATH9K_DYNACK` is disabled.

## Important APIs/Data Structures

- `ATH_DYN_BUF` fixes both dynamic ACK timestamp rings at 64 entries.
- `struct ath_dyn_rxbuf` stores ACK receive timestamps with head/tail indexes.
- `struct ts_info` stores a transmit timestamp and frame duration.
- `struct haddr_pair` records destination/source MAC address pairs for matching TX frames to ACKs.
- `struct ath_dyn_txbuf` stores address pairs and TX timestamp metadata in a ring.
- `struct ath_dynack` is the owning state: enable flag, current ACK timeout, last timeout computation timestamp, tracked node list, queue spinlock, ACK ring, and TX-status ring.
- Public hooks are `ath_dynack_init`, `ath_dynack_reset`, node init/deinit, `ath_dynack_sample_ack_ts`, and `ath_dynack_sample_tx_ts`.

## Control Flow

When dynamic ACK is enabled, users of this header call initialization during hardware setup, add/remove per-node tracking during station lifecycle, and feed timestamp samples from RX ACK and TX-status paths. The implementation can then correlate address pairs and timestamps to update `ackto`. When the feature is disabled, inline stubs preserve call sites without runtime work.

## Dependencies

The header depends on kernel list/spinlock/sk_buff types through including translation units, Ethernet address length, `struct ath_hw`, `struct ath_node`, `struct ath_tx_status`, and `struct ieee80211_sta`. It intentionally contains only declarations and data layout, with implementation in the dynamic ACK source.

## Integration Points

The integration surface is the ath9k hardware and station lifecycle: hardware initialization/reset, node allocation/free, RX ACK processing, and TX completion processing. `struct ath_dynack` is expected to live inside broader ath9k hardware state and be protected by `qlock` around timestamp queue access.

## Risks

Ring head/tail handling and timestamp wraparound are the major correctness risks for the implementation behind this header. The no-op fallback also means call sites must not depend on side effects when `CONFIG_ATH9K_DYNACK` is off. Since address pairs are stored per TX sample, mismatched frame parsing could poison ACK-timeout decisions.

## Test/Build Signals

Build coverage should include both `CONFIG_ATH9K_DYNACK=y` and disabled configurations to verify the real declarations and inline stubs. Runtime signals are changing ACK timeout values, stable node list cleanup, and absence of queue corruption under concurrent TX/RX timestamp sampling.
