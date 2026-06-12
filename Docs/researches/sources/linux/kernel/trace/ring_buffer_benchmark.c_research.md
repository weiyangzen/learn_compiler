# Research: sources/linux/kernel/trace/ring_buffer_benchmark.c

## Purpose
`ring_buffer_benchmark.c` is a loadable benchmark and stress-test module for the generic tracing ring buffer. It creates a producer thread that hammers a one-megabyte overwrite-mode ring buffer, optionally creates a consumer thread, validates event contents, and prints throughput and drop statistics with `trace_printk()`.

## Important APIs/Data Structures
- Module parameters `disable_reader`, `write_iteration`, `producer_nice`, `consumer_nice`, `producer_fifo`, and `consumer_fifo` tune benchmark behavior and thread scheduling.
- `struct rb_page` mirrors the ring-buffer page layout enough for page-mode validation.
- `read_event()` consumes one event with `ring_buffer_consume()` and validates the stored CPU ID.
- `read_page()` uses `ring_buffer_alloc_read_page()`, `ring_buffer_read_page()`, and `ring_buffer_read_page_data()` to validate page extraction.
- `ring_buffer_producer()` reserves events with `ring_buffer_lock_reserve()`, writes CPU IDs, commits them, and prints benchmark stats.
- `ring_buffer_consumer_thread()` alternates between event reads and page reads.

## Control Flow
Module initialization allocates a one-megabyte ring buffer in overwrite mode. If the reader is enabled, it creates a consumer kthread. It then starts a producer kthread and applies requested scheduler policy or nice values to both threads.

The producer thread repeatedly resets the buffer, wakes the consumer and waits for `read_start`, runs a ten-second write loop, reports stats, then sleeps for ten seconds before repeating. The write loop attempts `write_iteration` reservations per timestamp read, commits successful entries, counts misses, and periodically wakes the consumer.

The consumer toggles between event-by-event and page-by-page reading each cycle. It drains all online CPU buffers until no event/page is found, sleeps until the producer wakes it, and completes `read_done` when the producer asks it to finish.

On module exit, the producer and optional consumer are stopped and the ring buffer is freed.

## Dependencies
- Generic ring buffer APIs from `linux/ring_buffer.h`.
- Kthreads, completions, scheduler policy helpers, nice values, ktime, module parameters, CPU iteration, and local atomic types.
- `trace_printk()` for benchmark reporting.
- UAPI scheduler type definitions for FIFO scheduling helpers.

## Integration Points
- Directly exercises reserve/commit, consume, reset, overrun counters, entry counters, page extraction, and sub-buffer size APIs from `ring_buffer.c`.
- Uses normal kernel kthreads and scheduler knobs to model different producer/consumer priority relationships.
- Validation failures trigger `WARN_ON(1)` through the `TEST_ERROR()` macro.

## Risks
- The producer deliberately hammers the buffer for ten seconds and can stall or heavily load the system, especially on non-preemptible kernels.
- In overwrite mode, expected overruns are part of the benchmark; interpretation must consider whether the reader is disabled or lower priority.
- Page validation assumes ring-buffer event encodings and commit layout; format changes in the core ring buffer require updating the benchmark parser.
- The `reader_finish` flag and completions are simple synchronization tailored to this module, not a general producer-consumer pattern.

## Test/Build Signals
- Successful module load starts recurring benchmark cycles and emits `trace_printk()` lines for time, overruns, read count, entries, missed reservations, hits, and nanoseconds per entry.
- With the reader enabled, no `TEST_ERROR()` warning should fire while consumed payload CPU IDs match the buffer CPU.
- Running with `disable_reader=1` should report reader disabled and stress overwrite behavior.
- Build requires the ring buffer API, kthread/completion support, and scheduler helper availability.
