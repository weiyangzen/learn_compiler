# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_ptp.c

## Purpose
This file implements Precision Time Protocol support for the Intel igc driver, centered on i225-style hardware clocks. It provides PHC registration, clock adjustment, time reads/writes, external timestamp and periodic output pin programming, RX/TX hardware timestamp enablement, TX timestamp completion, PCIe PTM cross timestamping, and reset/suspend restoration of the PTP state.

## Important APIs/Data Structures
- `igc_ptp_init()`, `igc_ptp_stop()`, `igc_ptp_suspend()`, and `igc_ptp_reset()` are the lifecycle entry points used by probe, removal, suspend, and reset paths.
- `igc_ptp_hwtstamp_set()` and `igc_ptp_hwtstamp_get()` implement network timestamp configuration with a shadow copy in `adapter->tstamp_config`.
- `igc_ptp_read()`, `igc_ptp_write_i225()`, `igc_ptp_adjfine_i225()`, `igc_ptp_adjtime_i225()`, `igc_ptp_gettimex64_i225()`, and `igc_ptp_settime_i225()` back `struct ptp_clock_info`.
- `adapter->ptp_caps`, `adapter->ptp_clock`, `adapter->sdp_config`, `adapter->perout`, and `adapter->tx_tstamp[]` are the main PTP-facing state.
- `struct igc_tx_timestamp_request` entries use a register mask and low/high register pair for the four TX timestamp slots.
- Locks split ownership: `tmreg_lock` protects SYSTIM and auxiliary time registers, `ptp_tx_lock` protects TX timestamp request state, `free_timer_lock` protects timer 1 reads, and `ptm_lock` serializes PTM transactions.

## Control Flow
Initialization programs the TX timestamp slot descriptors, fills the i225 `ptp_clock_info` callbacks and pin descriptors, optionally enables cross timestamping if PCIe PTM is available, initializes locks, and registers the PHC. Timestamp mode changes first update TX timestamping, then RX timestamping; TX setup toggles per-ring `IGC_RING_FLAG_TX_HWTSTAMP`, while RX setup programs `IGC_RXPBS`, every `IGC_SRRCTL(i)`, and `IGC_TSYNCRXCTL`.

TX timestamp completion is interrupt-driven through `igc_ptp_tx_tstamp_event()`. It takes `ptp_tx_lock`, reads `IGC_TSYNCTXCTL`, handles timestamp register 0 with a hardware bug workaround that reads `TXSTMPH_0`, then drains registers 1 through 3. Completion either calls `skb_tstamp_tx()` for SKB traffic or `xsk_tx_metadata_complete()` for AF_XDP metadata before freeing the pending request. `igc_ptp_tx_hang()` separately times out stale requests after `IGC_PTP_TX_TIMEOUT`.

PTP feature enable handles `PTP_CLK_REQ_EXTTS`, `PTP_CLK_REQ_PEROUT`, and `PTP_CLK_REQ_PPS`. External timestamp and periodic-output requests choose an SDP pin through `ptp_find_pin()`, update direction through CTRL/CTRL_EXT, program `IGC_TSSDP`, then set `IGC_TSAUXC` and `IGC_TSIM` masks. Periodic output either uses frequency-output mode for supported half-period values or target-time interrupts with a start time pushed at least two seconds into the future.

Cross timestamping uses `igc_ptp_getcrosststamp()` to serialize PTM cycles, `igc_phc_get_syncdevicetime()` to trigger and poll `IGC_PTM_STAT`, and `get_device_system_crosststamp()` to pair device and system counter values.

## Dependencies
The file depends on igc adapter, ring, TX buffer, and register definitions from `igc.h` and the register macros in `igc_regs.h`. It uses kernel PTP APIs (`ptp_clock_register`, `ptp_clock_info`, pin functions), hwtstamp APIs, PCIe PTM helpers, x86 ART counter conversion when available, XDP socket metadata helpers, and device register access through `rd32`, `wr32`, and `wrfl`.

## Integration Points
Network timestamp ioctls or netlink paths call `igc_ptp_hwtstamp_set/get()`. The TX path allocates entries in `adapter->tx_tstamp[]` and the interrupt path calls `igc_ptp_tx_tstamp_event()`. RX receive code consumes `igc_ptp_rx_pktstamp()`. AF_XDP pool teardown can call `igc_ptp_clear_xsk_tx_tstamp_queue()` to release pending XSK timestamp references. Reset, suspend, and device removal paths invoke the PTP lifecycle functions to preserve PHC time and restore hardware programming.

## Risks
Register sequencing is race-sensitive, especially around TX timestamp register 0, where reading the high register both works around interrupt delivery and can clear status. TX timestamp requests use a union for SKB and XSK state, so incorrect `buffer_type` handling can free the wrong object or miss a completion. PTM cycles can fail transiently around system clock adjustments and are retried, but repeated errors return timeout. Pin programming must avoid enabling one SDP as input and output at the same time. RX timestamping changes every queue's `SRRCTL`, so reset order and queue lifetime matter.

## Test/Build Signals
Build coverage requires `CONFIG_PTP_1588_CLOCK`-compatible kernel APIs, PCIe PTM helpers, and XDP socket metadata symbols. Runtime signals include PHC registration logs (`PHC added`/`PHC removed`), hwtstamp configuration success, TX timestamp timeout warnings, PTM error messages, and cross timestamp availability only when `CONFIG_X86_TSC` and PCIe PTM are active. Useful tests include `phc2sys`/`testptp` clock operations, `ethtool -T`, `SO_TIMESTAMPING` TX/RX timestamp traffic, PPS/perout pin exercises, suspend/resume, reset under active timestamping, and AF_XDP TX metadata completion.
