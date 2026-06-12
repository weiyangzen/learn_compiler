# Research: sources/linux/drivers/net/ethernet/qlogic/qede/qede_ptp.c

## Purpose

`qede_ptp.c` implements Precision Time Protocol and hardware timestamping support for PF QEDE devices. It wraps QED PTP hardware operations in Linux PHC (`ptp_clock`) callbacks, maps userspace `SIOCSHWTSTAMP`/netdev hardware timestamp configuration into firmware filter settings, tracks a cyclecounter/timecounter pair, and connects RX/TX packet timestamp paths to SKB timestamp metadata.

## Important APIs and Data Structures

- Public QEDE APIs: `qede_ptp_enable()`, `qede_ptp_disable()`, `qede_hwtstamp_set()`, `qede_hwtstamp_get()`, `qede_ptp_get_ts_info()`, `qede_ptp_tx_ts()`, and `qede_ptp_rx_ts()`.
- PHC callbacks: `qede_ptp_adjfine()`, `qede_ptp_adjtime()`, `qede_ptp_gettime()`, `qede_ptp_settime()`, and `qede_ptp_ancillary_feature_enable()`.
- Internal timestamp helpers: `qede_ptp_task()` polls TX timestamp availability; `qede_ptp_read_cc()` reads the hardware cycle counter; `qede_ptp_cfg_filters()` converts Linux TX/RX timestamp filter requests to QED PTP filter enums.
- Core data structure: `struct qede_ptp` stores QED PTP ops, `ptp_clock_info`, `cyclecounter`, `timecounter`, registered `ptp_clock`, TX timestamp work item, current TX SKB, start jiffies, back pointer to `struct qede_dev`, spinlock, ioctl/filter state, and requested TX/RX types.

## Control Flow

PTP enable starts in `qede_ptp_enable()`, which allocates `struct qede_ptp`, attaches QED PTP ops from `edev->ops->ptp`, stores it in `edev->ptp`, calls `qede_ptp_init()` to enable hardware and initialize lock/work/cyclecounter/timecounter, applies existing filters, fills `ptp_clock_info`, and registers a PHC with `ptp_clock_register()`. Failure unwinds by freeing the PTP object and clearing `edev->ptp`; failed PHC registration calls `qede_ptp_disable()`.

Timestamp configuration starts from `qede_hwtstamp_set()`. It rejects requests when the netdev is down or PTP is unsupported, accepts only `HWTSTAMP_TX_ON` and `HWTSTAMP_TX_OFF`, records the requested TX type and RX filter, calls `qede_ptp_cfg_filters()`, and returns the possibly normalized RX filter to the caller. `qede_ptp_cfg_filters()` maps broad or unsupported Linux filters to firmware-supported QED filter modes and sets or clears `QEDE_FLAGS_TX_TIMESTAMPING_EN`.

TX timestamping is initiated from the fast path by `qede_ptp_tx_ts()` when an SKB carries `SKBTX_HW_TSTAMP`. The driver supports only one outstanding timestamp. It uses `QEDE_FLAGS_PTP_TX_IN_PRORGESS` as a bit lock, checks whether TX timestamping is enabled, takes an SKB reference, records the start time, marks `SKBTX_IN_PROGRESS`, and schedules `qede_ptp_task()`. The work item repeatedly calls QED `read_tx_ts()` until a timestamp appears or `QEDE_PTP_TX_TIMEOUT` expires, then converts cycles to nanoseconds through `timecounter_cyc2time()`, reports the timestamp with `skb_tstamp_tx()`, frees the SKB reference, and clears the in-progress bit.

RX timestamping is called by `qede_ptp_rx_ts()` after the RX fast path detects a timestamped PTP packet. It serializes QED `read_rx_ts()` with the PTP lock, converts cycles to nanoseconds, and writes `skb_hwtstamps(skb)->hwtstamp`.

PHC operations use the same state. `adjfine()` converts scaled ppm to ppb and calls QED `adjfreq()` only when the QEDE interface is open under the QEDE lock. `adjtime()`, `gettime()`, and `settime()` update or read the software `timecounter` under the PTP spinlock. Ancillary PHC features are explicitly unsupported.

Disable flow unregisters the PHC, cancels outstanding TX timestamp work, frees any held SKB, clears the in-progress bit, disables hardware PTP through QED ops, frees the PTP object, and clears `edev->ptp`.

## Dependencies

- Linux PTP/time APIs: `ptp_clock_kernel.h`, `ptp_clock_info`, `ptp_clock_register()`, `cyclecounter`, `timecounter`, `timespec64`, and timestamping flags.
- Linux net timestamp APIs: `kernel_hwtstamp_config`, hardware timestamp filter enums, `kernel_ethtool_ts_info`, `skb_tstamp_tx()`, and `skb_hwtstamps()`.
- QEDE core state and locking: `struct qede_dev`, `__qede_lock()`, driver state bits, `edev->flags`, and `edev->ptp_skip_txts`.
- QED PTP hardware ops: `enable`, `disable`, `read_cc`, `read_rx_ts`, `read_tx_ts`, `adjfreq`, and `cfg_filters`.

## Integration Points

- `qede_main.c` enables PTP for PF devices during probe, disables it during remove, reports timestamp capabilities through ethtool, and tells QED vport start to handle PTP packets when PTP is enabled.
- `qede_fp.c` calls `qede_ptp_tx_ts()` for TX SKBs requesting hardware timestamps and calls the inline `qede_ptp_record_rx_ts()` from `qede_ptp.h` during RX completion processing.
- Userspace integration is through netdev hardware timestamp operations and ethtool timestamp info.
- QED firmware integration handles actual PHC reads, TX/RX timestamp register reads, frequency adjustment, and packet filter programming.

## Risks

- Only one outstanding TX timestamp is supported; callers requesting concurrent timestamps increment `ptp_skip_txts`. Mishandling the in-progress bit or SKB reference can leak SKBs or block future timestamps.
- `qede_ptp_task()` reschedules itself until timeout; failure to cancel it during teardown can race with freed PTP state.
- `adjfine()` rejects adjustment when the interface is not open, while `adjtime()` and `settime()` operate on the timecounter without requiring open state. This distinction matters for user-visible PHC behavior.
- Filter normalization changes requested RX filters to broader supported modes; userspace may observe a different `rx_filter` than requested.
- QED PTP ops are serialized by a spinlock because hardware API invocation and counter state share protection. Adding calls outside that lock risks inconsistent time conversion.

## Test and Build Signals

- Build coverage requires QEDE with QED PTP ops available and Linux PTP clock support.
- Runtime signals include successful PHC registration, nonnegative PHC index in ethtool timestamp info, accepted hardware timestamp configuration while the interface is up, TX SKBs completing with hardware timestamps, RX PTP packets receiving timestamps, and `ptp_skip_txts` remaining low under expected traffic.
- Failure signals include `PTP HW enable failed`, PHC registration errors, `Invalid Rx timestamp`, TX timestamp timeouts, and rejected hwtstamp requests when the device is down or unsupported.
- Useful tests include `ethtool -T`, hardware timestamp set/get, PHC read/set/adjust operations, TX timestamp timeout behavior, interface close/remove while a timestamp is pending, and RX filter variants for PTP v1/v2 L2/L4 events.
