# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_ptp.c

## Purpose
`aq_ptp.c` implements Precision Time Protocol support for Atlantic hardware when `CONFIG_PTP_1588_CLOCK` is reachable. It registers a Linux PTP hardware clock, manages dedicated PTP TX/RX and hardware timestamp rings, configures timestamp filters, adjusts hardware clock time/frequency, handles TX/RX timestamp delivery, supports GPIO periodic output/external timestamp events, and maintains PTP statistics.

## Important APIs/Data Structures
- `struct aq_ptp_s` owns PTP clock state, timestamp config, PTP rings, skb timestamp queue, NAPI, GPIO/polling state, filters, offsets, locks, and vector metadata.
- `struct ptp_skb_ring` stores TX SKBs awaiting hardware timestamps; `struct ptp_tx_timeout` detects stuck timestamp completions.
- `aq_ptp_init()`, `aq_ptp_unregister()`, and `aq_ptp_free()` manage PTP object and clock lifetime.
- `aq_ptp_ring_alloc/init/start/stop/deinit/free()` manage dedicated PTP rings.
- `aq_ptp_xmit()`, `aq_ptp_tx_hwtstamp()`, and `aq_ptp_extract_ts()` are datapath timestamp hooks.
- `aq_ptp_hwtstamp_config_set/get()` configures L2/L3L4 filters and `AQ_NIC_PTP_DPATH_UP`.
- PTP clock callbacks `aq_ptp_adjfine()`, `aq_ptp_adjtime()`, `aq_ptp_gettime()`, and `aq_ptp_settime()` call hardware ops.

## Control Flow
Initialization checks that the hardware is Atlantic A1-style, provides PTP timestamp ops, firmware can enable PTP, and firmware mailbox capabilities report PHY PTP enabled. It loads per-speed ingress/egress offsets, allocates `aq_ptp_s`, initializes locks and GPIO pin descriptors, registers the PTP clock, adds NAPI, stores the PTP IRQ vector, enables PTP in firmware, initializes the clock to wall time, and reserves filters.

The PTP NAPI poll updates/cleans the PTP TX ring, receives hardware timestamp completions from `hwts_rx`, fills that ring again, receives PTP RX packets, cleans/fills the PTP RX ring, and re-enables the PTP IRQ when budget allows. TX timestamped packets are queued in `ptp_skb_ring`, mapped to the PTP TX ring under `ptp_ring_lock`, and completed later by `aq_ptp_tx_hwtstamp()`. RX timestamp extraction delegates to hardware `rx_extract_ts()` and applies ingress offset.

GPIO EXTS polling uses delayed work to repeatedly read sync timestamps and notify `ptp_clock_event()` when values change.

## Dependencies
It depends on Linux PTP clock, PTP classifier, interrupt, clocksource, NAPI, delayed work, skb timestamp APIs, and local `aq_nic.h`, `aq_ptp.h`, `aq_ring.h`, `aq_phy.h`, and `aq_filters.h`. It requires hardware ops implemented primarily in `hw_atl_b0.c`, such as PTP timestamp read/adjust, GPIO pulse, external timestamp enable, timestamp conversion, RX timestamp extraction, and hardware timestamp ring operations.

## Integration Points
`aq_nic_init()` creates PTP and its rings; `aq_nic_start()` starts the PTP datapath and allocates the PTP IRQ; `aq_nic_stop()` and `aq_nic_deinit()` tear it down. `aq_ring.c` calls `aq_ptp_ring()` and `aq_ptp_extract_ts()` during RX cleaning and calls `aq_ptp_tx_hwtstamp()` when hardware timestamp completions are consumed. `aq_nic_update_link_status()` resets PTP time offsets and starts/stops EXTS polling on link changes.

## Risks
- TX timestamp completion depends on `ptp_skb_ring` order matching hardware timestamp completion order; overflow or timeout drops queued SKBs.
- Filter setup reserves scarce L2/L3L4 filter locations and must be released exactly once.
- GPIO EXTS support relies on polling and repeated reads to stabilize timestamps.
- Hardware ops are optional; initialization silently disables PTP when required hooks or firmware capabilities are absent.
- The listed source contains apparent duplicated tokens/lines in `aq_ptp_convert_to_hwtstamp()`, `aq_ptp_irq_alloc()`, and nearby areas, which are build-risk signals in this snapshot.

## Test/Build Signals
Build coverage should include `CONFIG_PTP_1588_CLOCK` enabled and disabled, because `aq_ptp.h` provides stubs for disabled builds. Runtime signals include successful `ptp_clock_register()`, `SIOCSHWTSTAMP`-style filter configuration, PTP TX timestamp delivery before timeout, RX timestamp extraction on UDP and Ethernet PTP traffic, GPIO perout/extts behavior, PTP stats reporting, and clean teardown without leaked SKBs or filters.
