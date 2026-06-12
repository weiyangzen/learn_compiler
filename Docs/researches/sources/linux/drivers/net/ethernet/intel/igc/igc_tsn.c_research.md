# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_tsn.c

## Purpose
This file implements igc Time-Sensitive Networking offload setup. It programs frame preemption, time-aware shaping, credit-based shaping, launch time, strict priority, TSN transmit mode, queue windows, packet-buffer sizing, and i226-specific retry-buffer errata handling.

## Important APIs/Data Structures
- `igc_fpe_init()` initializes `adapter->fpe` and registers `ethtool_mmsv_ops` for MAC Merge verification.
- `igc_fpe_clear_preempt_queue()` and `igc_fpe_save_preempt_queue()` manage per-TX-ring `preemptible` state based on mqprio preemptible traffic classes.
- `igc_fpe_get_supported_frag_size()` rounds requested fragment sizes to supported values of 64, 128, 192, or 256 bytes.
- `igc_tsn_offload_apply()` and `igc_tsn_reset()` are the main entry points for applying current adapter/ring TSN state to hardware.
- Ring fields used here include `start_time`, `end_time`, `launchtime_enable`, `cbs_enable`, `idleslope`, `hicredit`, `reg_idx`, and `preemptible`.
- Adapter state includes `taprio_offload_enable`, `strict_priority_enable`, `cycle_time`, `base_time`, `qbv_count`, `link_speed`, and TSN flag bits such as `IGC_FLAG_TSN_QBV_ENABLED`, `IGC_FLAG_TSN_QAV_ENABLED`, and `IGC_FLAG_TSN_PREEMPT_ENABLED`.

## Control Flow
MAC Merge setup starts with `igc_fpe_init()`, then ethtool callbacks can toggle transmit preemption through `igc_fpe_configure_tx()` or send SMD-V/SMD-R verification frames through `igc_fpe_send_mpacket()`. SMD frames are allocated as zeroed 60-byte SKBs, DMA-mapped, described with an advanced TX descriptor, and flushed on a CPU-selected TX ring.

`igc_tsn_offload_apply()` determines whether switching between legacy and TSN transmit mode requires a full adapter reset. If not, it directly calls `igc_tsn_reset()`. Reset first toggles empty-address receive support for pMAC mode, computes new TSN flags, then either disables offload or enables it.

Disable flow restores default packet-buffer sizes, Qbv cycle registers, queue windows, queue controls, TX priorities, retry-buffer settings, and arbitration. Enable flow programs TSAUXC, TSN packet-buffer sizes, i226 retry-buffer thresholds, optional reversed TX arbitration, per-queue windows and launch-time/preemptible/CBS bits, TQAV control flags, minimum fragment size, cycle time, and base time. If current SYSTIM is past the configured base time, base time is advanced to the next cycle; for i226 future scheduling, a high-resolution timer may be started and `FUTSCDDIS` used.

## Dependencies
The file depends on `igc.h`, `igc_base.h`, `igc_hw.h`, and `igc_tsn.h` for adapter/ring definitions, descriptor helpers, device-id checks, and TSN bit definitions. It also uses ethtool MAC Merge state machine APIs, traffic-control mqprio/taprio state, Linux DMA mapping, SKB allocation, hrtimer support through adapter state, and igc register access macros.

## Integration Points
Traffic-control offload paths set per-ring CBS, taprio, launch-time, and preemption fields before calling `igc_tsn_offload_apply()`. ethtool MAC Merge verification calls into the `igc_mmsv_ops` callbacks. Reset and link-speed changes call `igc_tsn_reset()` or `igc_tsn_adjust_txtime_offset()` to reprogram hardware. RX receive code can use the paired header helper to consume SMD verification packets.

## Risks
TSN mode changes may require a reset; direct reprogramming while the netdev is running is intentionally avoided only when `igc_tsn_will_tx_mode_change()` detects a transmit-mode transition. Base-time arithmetic depends on nanosecond cycle values and current SYSTIM reads, so zero or invalid cycle values from callers would be dangerous. SMD frame TX uses `smp_processor_id()` to select a TX ring and assumes descriptor availability. CBS is only programmed for queues 0 and 1; configuration for higher queues is ignored. FPE priority bits depend on both global `tx_enabled` and per-ring preemptible state, so stale mqprio mapping can misclassify queues.

## Test/Build Signals
Compile signals include availability of ethtool MAC Merge APIs, TSN register definitions, and ring fields. Runtime tests should cover taprio offload enable/disable, CBS on queues 0 and 1, launch-time TX, strict priority, FPE verification packets, mqprio preemptible traffic classes, link-speed changes that affect `IGC_GTXOFFSET`, and adapter reset while TSN is active. Hardware logs for SMD send failures and empty-address filter failures are important failure indicators.
