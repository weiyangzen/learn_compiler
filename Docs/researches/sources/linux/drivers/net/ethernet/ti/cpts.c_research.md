# Research: sources/linux/drivers/net/ethernet/ti/cpts.c

## Purpose

`cpts.c` implements the TI Common Platform Time Sync block as a Linux PTP hardware clock provider. It converts the 32-bit CPTS hardware counter into nanoseconds, registers a PHC, handles RX/TX PTP packet timestamps, external timestamp events, reference-clock setup, and CPTS event FIFO servicing for Ethernet drivers that embed the CPTS block.

## Important APIs/Data Structures

- Exported lifecycle/API functions: `cpts_create()`, `cpts_release()`, `cpts_register()`, `cpts_unregister()`, `cpts_misc_interrupt()`, `cpts_rx_timestamp()`, and `cpts_tx_timestamp()`.
- `struct cpts_skb_cb_data` overlays `skb->cb` with a PTP message/sequence identifier and timeout used for timestamp matching.
- The module relies on `struct cpts` and `struct cpts_event` from `cpts.h`; `events` stores pending RX/TX/HW timestamp events and `pool` recycles fixed `CPTS_MAX_EVENTS` entries.
- `cpts_info` is the `ptp_clock_info` template supplying `adjfine`, `adjtime`, `gettimex64`, `settime64`, `enable`, and auxiliary worker callbacks.
- Device-tree helpers parse optional `cpts_clock_mult`, `cpts_clock_shift`, and `cpts-refclk-mux` clock mux data.

## Control Flow

- `cpts_create()` allocates and initializes the driver state, parses DT clock configuration, gets/prepares the CPTS reference clock, initializes the `cyclecounter`, copies `cpts_info`, computes conversion mult/shift, and leaves PHC registration to `cpts_register()`.
- `cpts_register()` initializes event pools and TX queue, enables the reference clock and CPTS hardware, initializes the `timecounter`, registers the PTP clock, and schedules the overflow/housekeeping worker.
- Interrupt or polling paths call `cpts_fifo_read()`, which drains up to `CPTS_FIFO_DEPTH` FIFO entries, converts timestamps through `timecounter_cyc2time()`, dispatches push/roll/RX/TX/HW events, queues packet events for later matching, and completes push timestamp waits when IRQ mode is used.
- PTP get/adjust operations serialize on `ptp_clk_mutex`; gettime triggers a hardware `TS_PUSH`, waits or polls for the event, then reads the timecounter.
- RX timestamping resets the SKB MAC header, extracts PTP type and sequence ID, looks up a matching RX event, and writes `skb_hwtstamps()`. TX timestamping queues a referenced SKB and lets the PTP worker match a later TX event via `cpts_match_tx_ts()`.
- `cpts_unregister()` unregisters the PHC, disables interrupts/hardware, purges queued TX SKBs, and disables the clock.

## Dependencies

- Kernel PTP/timecounter APIs: `ptp_clock_register()`, `ptp_schedule_worker()`, `timecounter_*`, `cyclecounter_cyc2ns()`.
- Packet timestamp helpers from `ptp_classify`, `ptp_parse_header()`, `skb_tstamp_tx()`, and `skb_hwtstamps()`.
- Linux clock framework, OF clock provider/mux APIs, spinlocks, mutexes, completions, and SKB queues.
- Hardware register definitions and state layout from `cpts.h`.

## Integration Points

- Ethernet drivers call `cpts_rx_timestamp()` before handing RX SKBs upward and `cpts_tx_timestamp()` after requesting TX timestamping.
- Parent drivers can use `cpts_misc_interrupt()` from a shared interrupt handler or enable polling via `cpts_set_irqpoll()`.
- PTP user space sees a PHC through the registered `ptp_clock_info`; external timestamp requests toggle hardware push-enable bits in the CPTS control register.
- `cpts_create()` integrates with DT child clock nodes and optional refclk mux registration.

## Risks

- `cpts_ptp_adjfine()` contains two consecutive `mutex_lock(&cpts->ptp_clk_mutex)` calls and only one unlock in this snapshot, which would deadlock if compiled as shown.
- `cpts_calc_mult_shift()` assigns `maxsec = 10` unconditionally after the bounds check, which defeats the calculated wrap interval.
- Timestamp matching is based on PTP message type and sequence ID plus event type; reused sequence IDs or stale events can cause missed or incorrect matches if event cleanup timing is wrong.
- `struct cpts_skb_cb_data` uses `skb->cb`, so callers must not expect unrelated SKB control-block data to survive timestamp processing.
- Event pool exhaustion logs a warning and stops FIFO draining; heavy timestamp traffic can expose event loss if worker scheduling is delayed.

## Test/Build Signals

- Relevant build coverage comes from enabling `CONFIG_TI_CPTS` and drivers that call the exported CPTS symbols.
- Functional signals include successful PHC registration, `ptp4l`/`phc2sys` operation, RX/TX hardware timestamp delivery, external timestamp events, and no CPTS FIFO/pool warnings under load.
- Static checks should flag the duplicate mutex lock and suspicious unconditional `maxsec` assignment in this repository snapshot.
