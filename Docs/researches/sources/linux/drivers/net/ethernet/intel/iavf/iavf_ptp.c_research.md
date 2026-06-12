# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_ptp.c

## Purpose
`iavf_ptp.c` implements PTP hardware clock support for the Intel IAVF virtual function driver when the PF exposes 1588 capabilities over virtchnl. It manages Rx hardware timestamp enablement, indirect PHC reads through the PF, PTP clock registration, capability changes, queued PTP AQ commands, and extension of 32-bit descriptor timestamps into 64-bit nanosecond values.

## Important APIs/Data Structures
Key exported APIs are `iavf_ptp_init()`, `iavf_ptp_release()`, `iavf_ptp_process_caps()`, `iavf_ptp_cap_supported()`, `iavf_ptp_set_ts_config()`, and `iavf_ptp_extend_32b_timestamp()`. Internal helpers include `iavf_ptp_set_timestamp_mode()`, `iavf_allocate_ptp_cmd()`, `iavf_queue_ptp_cmd()`, `iavf_send_phc_read()`, and `iavf_read_phc_indirect()`.

The file works through `struct iavf_adapter` and its `adapter->ptp` member, especially `ptp.info`, `ptp.clock`, `ptp.hw_caps`, `ptp.aq_cmds`, `ptp.aq_cmd_lock`, `ptp.phc_time_waitqueue`, `ptp.cached_phc_time`, `ptp.cached_phc_updated`, `ptp.phc_time_ready`, and `ptp.hwtstamp_config`. It uses `struct iavf_ptp_aq_cmd` to queue flex-array virtchnl messages and `struct kernel_hwtstamp_config` for user timestamping requests.

## Control Flow
Timestamp configuration enters through `iavf_ptp_set_ts_config()`, which validates flags, rejects Tx timestamping, translates any supported Rx filter request into `HWTSTAMP_FILTER_ALL`, and toggles `IAVF_TXRX_FLAGS_HW_TSTAMP` on all active Rx rings. Capability checks are centralized in `iavf_ptp_cap_supported()`, which requires `IAVF_PTP_ALLOWED(adapter)` and verifies every requested bit is present in `adapter->ptp.hw_caps.caps`.

PTP clock reads are indirect: `iavf_ptp_gettimex64()` calls `iavf_read_phc_indirect()`, which clears `phc_time_ready`, captures pre/post system timestamps, queues `VIRTCHNL_OP_1588_PTP_GET_TIME`, waits up to `HZ` on `phc_time_waitqueue`, then returns `cached_phc_time`. `settime64` is deliberately unsupported. Auxiliary worker flow calls `iavf_ptp_cache_phc_time()` about twice per second so Rx timestamp extension has a recent PHC base.

Initialization checks `VIRTCHNL_1588_PTP_CAP_READ_PHC`, registers a `ptp_clock_info`, stores `rx_ring->ptp`, and schedules the PTP auxiliary worker. Release unregisters the clock, frees queued PTP commands under `aq_cmd_lock`, clears `IAVF_FLAG_AQ_SEND_PTP_CMD`, resets hwtstamp config, and disables Rx timestamps. Capability changes can add/remove the clock and force Rx timestamping off if the PF withdraws `RX_TSTAMP`.

## Dependencies
This file includes `iavf.h` and `iavf_ptp.h`. It depends on kernel PTP APIs (`ptp_clock_register`, `ptp_clock_unregister`, `ptp_schedule_worker`, `ptp_read_system_prets`, `ptp_read_system_postts`), wait queues, delayed work, jiffies helpers, and `kernel_hwtstamp_config`. Virtchnl opcodes and structures include `VIRTCHNL_OP_1588_PTP_GET_TIME`, `virtchnl_phc_time`, and PTP capability bits. Data-path integration depends on `struct iavf_ring` flags defined in `iavf_txrx.h`.

## Integration Points
`iavf_virtchnl.c` is expected to send queued commands via `iavf_virtchnl_send_ptp_cmd()` and wake PHC readers when `VIRTCHNL_OP_1588_PTP_GET_TIME` completes. `iavf_txrx.c` consumes `rx_ring->ptp->cached_phc_time` and `iavf_ptp_extend_32b_timestamp()` when flex Rx descriptors contain valid hardware timestamps. Queue configuration in `iavf_virtchnl.c` requests `VIRTCHNL_PTP_RX_TSTAMP` when Rx timestamp capability is present.

## Risks
The PHC read path relies on PF response latency and returns `-EBUSY` after a one-second timeout. `iavf_ptp_cache_phc_time()` queues reads without reporting send failures, so stale `cached_phc_time` can degrade timestamp extension. `iavf_ptp_set_timestamp_mode()` writes ring flags directly; callers must ensure queue lifetime and adapter state make that safe. The 32-bit timestamp extension assumes the cached PHC time is within about 2.1 seconds of the event, with comments narrowing the expected operating window to around one second.

## Test/Build Signals
This implementation is built only when `CONFIG_PTP_1588_CLOCK` enables the declarations in `iavf_ptp.h`. Useful validation signals are successful module build with PTP enabled, PTP clock registration messages, `SIOCSHWTSTAMP` or ethtool timestamp configuration behavior, PF virtchnl replies for `GET_CAPS` and `GET_TIME`, and Rx packets receiving `skb_hwtstamps()` values when flex descriptors carry valid timestamps.
