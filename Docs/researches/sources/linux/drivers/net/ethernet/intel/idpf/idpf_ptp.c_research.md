# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_ptp.c

## Purpose
`idpf_ptp.c` implements Precision Time Protocol hardware clock support for IDPF. It negotiates PTP feature access, registers a PHC, reads and adjusts device time, supports cross timestamps, maintains cached PHC time for truncated packet timestamps, configures Rx/Tx timestamping, manages Tx timestamp latch state, and releases PTP resources.

## Important APIs/Data Structures
The file operates on `struct idpf_ptp`, `struct idpf_ptp_dev_clk_regs`, `struct idpf_ptp_dev_timers`, `struct idpf_ptp_vport_tx_tstamp_caps`, and `struct idpf_ptp_tx_tstamp`. It fills a `struct ptp_clock_info` with `gettimex64`, `settime64`, `adjfine`, `adjtime`, optional `getcrosststamp`, `verify`, `enable`, and `do_aux_work`.

Public functions include `idpf_ptp_get_features_access()`, `idpf_ptp_tstamp_extend_32b_to_64b()`, `idpf_ptp_extend_ts()`, `idpf_ptp_request_ts()`, `idpf_ptp_set_timestamp_mode()`, `idpf_tstamp_task()`, `idpf_ptp_get_txq_tstamp_capability()`, `idpf_ptp_init()`, and `idpf_ptp_release()`. Mailbox-backed operations are declared in the PTP header and implemented elsewhere in the IDPF virtchnl PTP path.

## Control Flow
Initialization checks PTP capability, allocates `adapter->ptp`, initializes device-specific PTP registers, queries PTP caps, initializes the read lock, registers the PTP clock, schedules periodic cache updates if device time can be read, restores base increment value if adjustment is supported, and optionally sets initial clock time to real time.

Clock reads use either direct register access or mailbox operations depending on negotiated capability. Direct reads enable shadow time, capture optional system pre/post timestamps, read low and high device clock registers under `read_dev_clk_lock`, and combine them. Cross timestamping similarly chooses direct or mailbox access and reports ART/ARM counter values where supported.

Clock set/adjust paths are mailbox-only in this file. Large time adjustments fall back to get-adjust-set. The periodic PTP worker updates cached PHC time on the adapter and all active Rx queues every 500 ms. Packet timestamp extension uses cached PHC time and rejects timestamps if the cache is older than two seconds.

Tx timestamp requests take a free latch from the vport capability list, `skb_get()` the SKB, mark `SKBTX_IN_PROGRESS`, and return the latch index for descriptor programming. Release drains free and in-use latch lists, increments flushed stats for in-use entries, consumes retained SKBs, cancels work, and frees capability storage.

## Dependencies
The file depends on `idpf.h`, `idpf_ptp.h`, Linux PTP clock APIs, PCI PTM/ART checks on x86, spinlocks, work items, jiffies, u64 stats, and virtchnl PTP mailbox helpers. It uses device-specific register operation callbacks to initialize PTP register pointers and command masks.

## Integration Points
`idpf_lib.c` calls `idpf_ptp_init()` during lifecycle setup and `idpf_ptp_release()` during teardown or init failure. Netdev hwtstamp operations in `idpf_lib.c` call `idpf_ptp_set_timestamp_mode()`. Ettool timestamp info/stats call into PTP state. Tx datapath code requests timestamp latch indices, and Rx datapath code uses queue PTP flags plus cached PHC time to extend received timestamps.

## Risks
PTP feature access is split between direct and mailbox modes; unsupported paths must return `-EOPNOTSUPP` rather than partially programming registers. Cached PHC time must remain fresh or packet timestamps are discarded. Tx latch list operations rely on correct locking and release ordering to avoid SKB leaks or use-after-free. The file contains suspicious duplicate calls in `idpf_tstamp_task()` (`idpf_ptp_get_tx_tstamp(vport)` twice), which may be intentional polling redundancy or a copy/paste issue. `idpf_ptp_adjfine()` logs errors but returns 0 even if mailbox adjustment fails, which can hide adjustment failures from callers.

## Test/Build Signals
Build signals include clean compilation with `CONFIG_PTP_1588_CLOCK` enabled and correct stubs when disabled. Runtime signals include PHC registration under `/dev/ptp*`, successful `ethtool -T`, `phc2sys`/`testptp` get/set/adjust operations, periodic worker execution, cross timestamp availability only on supported platforms, Tx/Rx timestamp delivery, and clean release with no retained SKBs.
