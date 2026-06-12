# Research: sources/linux/drivers/scsi/fnic/fnic_stats.h

## Purpose

`fnic_stats.h` defines the statistics structures shared across fnic SCSI, FCS, ISR, debugfs, and FC transport stats reporting paths.

## Important APIs/Data Structures

- `FNIC_MQ_MAX_QUEUES` bounds per-hardware-queue I/O counters.
- `struct stats_timestamps` records last reset and read times.
- `struct io_path_stats` tracks active I/O, completions, failures, allocation/null/not-found errors, total I/O, latency buckets, current maximum I/O time, and per-queue I/O counts.
- `struct abort_stats`, `struct terminate_stats`, and `struct reset_stats` track SCSI error-handling operations and firmware/host reset outcomes.
- `struct fw_stats` tracks active firmware requests, max concurrency, firmware resource errors, and firmware I/O errors.
- `struct vlan_stats` tracks VLAN/FIP discovery outcomes.
- `struct misc_stats` tracks ISR/ACK timing, CQ work, descriptor/data validation failures, frame errors, port speed, queue full/check condition, and readiness failures.
- `struct fnic_iport_stats` tracks fabric and target discovery/login counters.
- `struct fnic_stats` aggregates driver stats plus `struct fc_host_statistics`.
- `struct stats_debug_info` carries buffers used by debugfs stats formatting.

## Control Flow

The header itself has no executable flow, but its counters are incremented throughout the driver. SCSI command paths update I/O, abort, terminate, reset, firmware, and misc counters. FCS/FIP paths update frame/VLAN/iport counters. ISR paths update interrupt timing/count counters. Debugfs reads format `struct fnic_stats`; debugfs reset clears selected substructures and updates timestamps.

## Dependencies

The header depends on atomic64 counters, timespec64, and SCSI FC transport statistics. It declares `fnic_get_stats_data()` and `fnic_role_to_str()` for formatting/reporting code.

## Integration Points

`struct fnic` embeds `struct fnic_stats`. `fnic_debugfs.c` exposes these counters under debugfs and resets them. `fnic_main.c` maps hardware vNIC stats into `host_stats`. `fnic_scsi.c`, `fnic_fcs.c`, and `fnic_isr.c` update counters during data path, control path, and interrupt handling.

## Risks

The structures are reset with raw `memset()` in debugfs code despite containing `atomic64_t`; this is common in kernel code but assumes no concurrent semantic issue beyond counter races. `io_stats.ios` is sized to `FNIC_MQ_MAX_QUEUES`; hardware queue counts must remain within that bound. Some counters are related and should move together, such as active firmware requests and completions, or active I/O and completion skip accounting.

## Test/Build Signals

Build should catch type/API changes in FC host statistics. Runtime checks include debugfs stats formatting, stats reset behavior during active I/O, per-queue counter bounds under MSI-X, ISR timing fields changing under interrupt load, and host stats reporting through FC transport.
