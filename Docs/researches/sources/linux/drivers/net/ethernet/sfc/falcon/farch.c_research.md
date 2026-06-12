# Research: sources/linux/drivers/net/ethernet/sfc/falcon/farch.c

## Purpose

`farch.c` implements the shared Falcon-architecture hardware engine used by Falcon NIC revisions: special buffer table management, TX/RX descriptor queues, event queues, flush/drain handling, interrupt handling, common hardware initialization, RSS indirection programming, register self-tests, and B0-style filter table operations. It is the low-level queue/event/filter backend referenced by `falcon.c` NIC type tables.

## Important APIs and Data Structures

- Special buffer helpers allocate DMA memory and map it into the NIC buffer table: `ef4_alloc_special_buffer()`, `ef4_init_special_buffer()`, `ef4_fini_special_buffer()`, and `ef4_free_special_buffer()`.
- TX path APIs include `ef4_farch_tx_probe()`, `ef4_farch_tx_init()`, `ef4_farch_tx_write()`, `ef4_farch_tx_fini()`, `ef4_farch_tx_remove()`, and `ef4_farch_tx_limit_len()`.
- RX path APIs include `ef4_farch_rx_probe()`, `ef4_farch_rx_init()`, `ef4_farch_rx_write()`, `ef4_farch_rx_fini()`, `ef4_farch_rx_remove()`, and `ef4_farch_rx_defer_refill()`.
- Event path APIs include `ef4_farch_ev_probe()`, `ef4_farch_ev_init()`, `ef4_farch_ev_process()`, `ef4_farch_ev_read_ack()`, `ef4_farch_ev_fini()`, `ef4_farch_ev_remove()`, and `ef4_farch_ev_test_generate()`.
- Flush accounting uses `efx->active_queues`, `rxq_flush_pending`, `rxq_flush_outstanding`, per-TX `flush_outstanding`, RX `flush_pending`, `efx->flush_wq`, and software-generated drain events.
- Interrupt APIs include `ef4_farch_irq_enable_master()`, `ef4_farch_irq_disable_master()`, `ef4_farch_irq_test_generate()`, `ef4_farch_legacy_interrupt()`, `ef4_farch_msi_interrupt()`, and `ef4_farch_fatal_interrupt()`.
- Filter state is represented by `struct ef4_farch_filter_state`, `struct ef4_farch_filter_table`, and `struct ef4_farch_filter_spec`, with public operations for insert/remove/get/clear/count/list/restore/probe/remove/update scatter.

## Control Flow

Special buffers are allocated in probe functions, assigned buffer-table indices from `efx->next_buffer_table`, written into the hardware buffer table during queue init, cleared during queue fini, and freed during remove. TX, RX, and event rings all use this same mapping mechanism.

`ef4_farch_tx_write()` consumes software TX buffers between `write_count` and `insert_count`, creates hardware descriptors in host memory, uses a write memory barrier, then either pushes the first descriptor inline or rings the TX descriptor doorbell. TX initialization maps the ring, programs descriptor queue table fields, applies checksum-offload controls, and for B0 configures TX pacing.

`ef4_farch_rx_write()` builds descriptors for all newly added buffers, orders descriptor writes with a memory barrier, and updates the RX descriptor write pointer. RX initialization programs descriptor queue table fields, with revision-specific meaning for the jumbo/scatter bit.

`ef4_farch_ev_process()` scans the event queue until no present event or the RX budget is exhausted. It marks consumed events as all-ones, decodes event codes, and dispatches RX events, TX events, generated software events, driver events, and global events. RX event handling validates descriptor order and scatter fragments, maps hardware checksum/classification flags, tracks error counters, enforces multicast hash mismatch drops, and hands completed packets to `ef4_rx_packet()`. TX events complete batches, rewrite doorbells on FIFO-full events, and schedule resets on DMA errors.

Flush shutdown begins in `ef4_farch_fini_dmaq()`, which asks the NIC type to prepare flush, then calls `ef4_farch_do_flush()`. All TX queues are flushed immediately; RX queues are queued and issued up to the hardware limit of four concurrent requests. Flush completion events generate software drain events so queue event streams are emptied before `active_queues` reaches zero. Timeout handling checks TX descriptor tables for missed completions and can force accounting to zero after logging failure.

Common initialization in `ef4_farch_init_common()` programs descriptor cache SRAM base addresses and sizes, interrupt status DMA address, fatal interrupt masks, TX arbitration/push behavior, TX watchdog workaround, and B0 pacing defaults.

Filter insertion converts a generic `struct ef4_filter_spec` into Falcon table format, hashes or directly indexes it, searches for an equal replace target or free slot under `filter_lock`, respects priority and replacement rules, updates table search limits, writes hardware entries, and returns an encoded filter ID. Removal validates IDs and priority, clears hardware entries or restores automatic RX defaults, and restore rewrites all used entries after reset.

## Dependencies

This file depends on Linux interrupt, PCI, module, CRC32, bit operation, timer, wait queue, atomic, and network address APIs. Driver-local dependencies include `net_driver.h`, `bitfield.h`, `efx.h`, `nic.h`, `farch_regs.h`, `io.h`, and `workarounds.h`. It uses queue/channel structures and helpers provided by the wider driver, plus revision and workaround predicates shared with `falcon.c`.

## Integration Points

- `falcon.c` exposes most functions here through `falcon_a1_nic_type` and `falcon_b0_nic_type`.
- `ef4_farch_fini_dmaq()` calls Falcon NIC-type `prepare_flush()` and `finish_flush()` callbacks, so MAC wrapper isolation in `falcon.c` is part of DMA queue shutdown.
- Global event handling can be delegated back to the NIC type through `efx->type->handle_global_event`.
- Interrupt handlers schedule generic channel processing through `ef4_schedule_channel_irq()`, while event processing calls generic RX/TX completion helpers.
- Filter sync uses `net_device` receive mode and multicast address lists to update `efx->unicast_filter` and `efx->multicast_hash`, which `falcon.c` pushes into MAC wrapper registers.
- B0 RSS indirection is programmed here by `ef4_farch_rx_push_indir_table()` after `falcon_b0_rx_push_rss_config()` installs the key and software table.

## Risks

- Descriptor and event rings depend on strict memory ordering. Removing barriers before doorbells or interrupt enable can let hardware fetch stale descriptors or status.
- Flush/drain accounting is concurrent with hardware events and software-generated events. Incorrect atomic updates can hang queue shutdown or prematurely free active queues.
- RX event order handling schedules resets for unexpected descriptor gaps. Changes in scatter handling can convert recoverable partial drops into full device resets.
- Fatal interrupt handling disables bus mastering and rate-limits reset attempts. Misclassification can either disable a recoverable NIC or continue after a serious bus error.
- Filter table search limits must stay consistent with inserted depth and hardware fudge factors. Underestimating limits drops traffic; overextending limits risks hardware timeout and poor performance.
- Falcon A1 has degenerate or absent filter tables while B0 has mapped filter hardware. Code must tolerate zero-sized tables.
- Special buffer table index allocation is monotonic from `efx->next_buffer_table`; mismatched init/fini/remove ordering can leak buffer table entries or clear live rings.

## Test and Build Signals

- Build coverage should include Falcon A1 and B0, MSI and legacy interrupt modes, `CONFIG_RFS_ACCEL`, and zero-sized filter table cases.
- Queue tests should cover TX descriptor push versus doorbell, RX descriptor notification, TX/RX probe/init/fini/remove ordering, and descriptor length limiting at 4 KB boundaries.
- Event tests should exercise RX OK, RX error/discard, scatter continuation, bad-index recovery, TX completion, TX FIFO-full, generated fill/test/drain events, and driver flush events.
- Shutdown tests should validate flush success, RX flush retry, missed TX flush completion recovery, FLR cleanup through `ef4_farch_finish_flr()`, and timeout logging.
- Filter tests should cover insert, equal replacement, priority rejection, removal, retrieval, count/list, restore after reset, RX scatter updates, and RFS hint expiry when enabled.
- Runtime signals include logs for unexpected TX/RX events, RX descriptor fetch errors, flush retries/timeouts, fatal interrupt system errors, unknown driver events, and dropped event gaps.
