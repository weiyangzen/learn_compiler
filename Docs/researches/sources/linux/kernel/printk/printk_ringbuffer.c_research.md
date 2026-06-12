# Research: sources/linux/kernel/printk/printk_ringbuffer.c

## Purpose

`printk_ringbuffer.c` implements the lockless storage engine behind printk records. It manages descriptor reservation, text data allocation, commit/finalization, record extension, tail recycling, panic-time reads, and runtime initialization for externally supplied ringbuffer storage.

## Important APIs and Data Structures

- Public writer APIs: `prb_reserve()`, `prb_reserve_in_last()`, `prb_commit()`, `prb_final_commit()`, `prb_record_text_space()`.
- Public reader APIs: `prb_read_valid()`, `prb_read_valid_info()`, `prb_first_seq()`, `prb_first_valid_seq()`, `prb_next_seq()`, `prb_next_reserve_seq()`.
- Initialization API: `prb_init()` mirrors the static `DEFINE_PRINTKRB()` bootstrap layout.
- Internal data model uses `struct prb_desc`, `struct printk_info`, `struct prb_data_ring`, `struct prb_desc_ring`, `struct prb_data_block`, and logical positions/descriptor IDs with wrap counters.
- Descriptor states are encoded in `state_var` as `desc_reserved`, `desc_committed`, `desc_finalized`, and `desc_reusable`; `desc_miss` is a query result for stale IDs.

## Control Flow

Writers call `prb_rec_init_wr()`, then `prb_reserve()` to validate requested text size, disable local interrupts, reserve the next descriptor, assign a sequence number, finalize the previous descriptor if needed, allocate text data, and hand back `printk_info` plus a text buffer. Writers fill metadata/text, then call `prb_commit()` for extendable records or `prb_final_commit()` for immediately readable records. `prb_reserve_in_last()` can reopen the newest committed record from the same caller and resize its data block if the record has not been finalized.

Readers call `_prb_read_valid()` through public wrappers. The read path resolves the descriptor ID for a sequence, validates that the descriptor is finalized and still matches that sequence, copies metadata and text, then revalidates the descriptor to reject races with recycling. If the requested sequence was overwritten, readers advance to the current tail; if a record exists but data is lost, readers skip it. Panic CPU reads may skip unavailable holes to print later finalized records.

Space reclamation is split between descriptor and data rings. `desc_push_tail()` makes the oldest descriptor reusable, invalidates associated data via `data_push_tail()`, and advances the descriptor tail only when the next descriptor is safe as a tail. `data_push_tail()` walks data blocks, makes their descriptors reusable, and advances text tail positions. Memory-barrier comments labeled `LMM(...)` describe the ordering proof for these lockless transitions.

## Dependencies

This file depends on `printk_ringbuffer.h`, printk internals from `internal.h`, Linux atomics, IRQ flag control, string/memory helpers, errno values, KUnit visibility exports, warning macros, and panic/debug state helpers such as `panic_on_this_cpu()`, `debug_non_panic_cpus`, and `legacy_allow_panic_sync`.

## Integration Points

The main printk implementation stores and retrieves log records through this API. KUnit tests import selected symbols via `EXPORT_SYMBOL_IF_KUNIT()`. The header exposes iteration macros for console/printer users. The code also integrates with panic printing behavior so finalized records after a gap can still be emitted by the panic CPU.

## Risks

The highest risk is memory-ordering regressions: descriptor state, sequence numbers, data block IDs, and logical positions are deliberately ordered with acquire/release/full barriers. Reservation failures can occur when a reserved descriptor blocks recycling, so all writer paths must commit or final-commit after success. Incorrect `text_len` handling can make a record unreadable or truncate data. On 32-bit systems, the wrap-tag space is smaller, making ABA defense checks particularly important.

## Test and Build Signals

Build signals include `CONFIG_PRINTK` users and KUnit-only exports. Runtime signals include monotonically advancing sequences, detectable dropped records, no stale data after recycling, successful record extension before finalization, and stable panic-time reads. The companion KUnit test `printk_ringbuffer_kunit_test.c` stress-tests concurrent writers and a reader.
