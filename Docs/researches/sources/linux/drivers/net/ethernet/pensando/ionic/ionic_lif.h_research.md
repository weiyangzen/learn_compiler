# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_lif.h

## Purpose

`ionic_lif.h` declares the LIF-side driver state, queue-control wrappers, per-queue stats, deferred work state, queue reconfiguration parameters, optional PHC state, and public LIF APIs consumed by the rest of the Ionic driver.

## Important APIs/Data Structures

- Constants define AdminQ/NotifyQ lengths, default RX copybreak/TX budget, and helper booleans for address changes and sleepability.
- `struct ionic_tx_stats`, `struct ionic_rx_stats`, and `struct ionic_lif_sw_stats` hold software-visible per-queue and aggregate counters.
- `struct ionic_qcq` wraps one hardware queue with its completion queue, optional SG ring, DMA/CMB backing memory, NAPI context, interrupt info, DIM state, debugfs entry, and doorbell workaround work.
- `enum ionic_lif_state_flags` is the LIF state bitmap: initialized/up, link check requested, filter sync, firmware reset/stopping, split interrupts, broken state, DIM state, and CMB ring flags.
- `struct ionic_lif` is the central object tying `net_device`, device owner, locks, AdminQ/NotifyQ, TX/RX QCQ arrays, timestamp queues, RX filters, RSS resources, coalescing state, aux device, PHC, debugfs, and XDP program together.
- `struct ionic_phc` stores PTP cyclecounter/timecounter state, hwtstamp configuration, PTP registration, and LIF back pointer.
- `struct ionic_queue_params` snapshots queue-count, descriptor-count, RX features, XDP, interrupt split, and CMB settings for reconfiguration.
- Inline helpers initialize/apply queue params, convert coalescing microseconds to hardware units, and test TX timestamp queue feature state.
- Public prototypes expose LIF lifecycle, RX mode, queue reconfiguration, RSS, timestamp, PHC, and interrupt APIs.

## Control Flow

This header does not implement long control flow, but its inline queue-param helpers define the state transfer used by `ionic_reconfigure_queues()`. `ionic_init_queue_params()` snapshots mutable queue fields from `struct ionic_lif`; `ionic_set_queue_params()` writes them back and updates bitmap flags for split interrupts and CMB TX/RX rings. The PTP declarations are compiled as functional prototypes only when `CONFIG_PTP_1588_CLOCK` is enabled; otherwise static inline stubs return unsupported/no-op behavior.

## Dependencies

The header depends on Linux PTP, timecounter, timestamping, DIM, PCI, BPF/XDP-visible networking types via included headers, and internal `ionic_rx_filter.h` plus `ionic_api.h`. Because it embeds many kernel objects directly, users must include it in contexts where these kernel subsystem types are available.

## Integration Points

- `ionic_lif.c` is the primary implementation consumer of nearly every structure and prototype.
- `ionic_main.c` uses AdminQ/LIF declarations for command posting, notify service, and setup sequencing.
- `ionic_phc.c` owns the PHC function implementations declared here and accesses `struct ionic_lif` queue/filter helpers.
- Other Ionic files can inspect LIF state, queue stats, PHC time conversion, interrupt allocation, RSS configuration, and queue reconfiguration through these declarations.

## Risks

- `struct ionic_lif` is shared across many subsystems; adding fields or changing lock semantics can create lifetime and locking regressions.
- Queue parameter helpers update state bitmaps as well as scalar fields; callers must hold the appropriate queue/config locks.
- PTP stubs hide timestamp support when the config is disabled, so call sites must tolerate `-EOPNOTSUPP` or no-op behavior.
- `struct ionic_qcq` contains both DMA and CMB resources plus NAPI/IRQ ownership; partial initialization/free paths must keep flags accurate.

## Test/Build Signals

- Builds should be checked with `CONFIG_PTP_1588_CLOCK` enabled and disabled to validate both real prototypes and stub paths.
- Queue reconfiguration tests should exercise `ionic_queue_params` transitions for queue count, descriptor count, split interrupts, CMB, RX timestamp features, and XDP.
- Runtime checks should verify stats accumulation, NAPI registration, interrupt allocation/free, and PHC registration through the fields declared here.
