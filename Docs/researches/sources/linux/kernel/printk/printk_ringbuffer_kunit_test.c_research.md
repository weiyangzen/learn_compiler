# Research: sources/linux/kernel/printk/printk_ringbuffer_kunit_test.c

## Purpose

`printk_ringbuffer_kunit_test.c` stress-tests the lockless printk ringbuffer with concurrent writer kthreads and one reader validating record integrity under heavy wrap/recycle pressure.

## Important APIs and Data Structures

- `runtime_ms` module parameter controls test duration.
- `struct prbtest_rbdata` is embedded into each ringbuffer text payload and carries a counted string.
- `struct prbtest_data` shares the test pointer, ringbuffer, and wait queue.
- `struct prbtest_thread_data` identifies each writer.
- Core functions are `prbtest_writer()`, `prbtest_reader()`, `test_readerwriter()`, and cleanup wrappers for cpumasks/kthreads.
- The test uses `DEFINE_PRINTKRB(test_rb, 8, 5)` and reinitializes it via `prb_init()`.

## Control Flow

`test_readerwriter()` snapshots online CPUs, selects one reader CPU, and starts writer kthreads on the remaining CPUs. Each writer repeatedly chooses a random payload length, reserves a record, fills `prbtest_rbdata` with a CPU-specific repeating character plus NUL terminator, commits the record, and wakes the reader. Reservation failures are expected under pressure and are ignored.

The reader waits until `prb_read_valid()` returns a record, verifies that the read sequence did not go backward, checks payload size, termination, and repeated-byte content, then advances to `info.seq + 1`. A timer interrupts the reader after `runtime_ms`, and KUnit actions stop all writer kthreads and free cpumasks.

## Dependencies

The test depends on KUnit, KUnit resources/actions, kthreads, CPU hotplug read lock, cpumasks, timers, wait queues, random number generation, slab allocation, and `printk_ringbuffer.h`. It imports symbols from the KUnit export namespace.

## Integration Points

This suite is registered as `"printk-ringbuffer"` with `KUNIT_CASE_SLOW(test_readerwriter)`. It exercises the same public ringbuffer writer/reader APIs used by printk but runs against a private test ringbuffer, avoiding interference with the system printk buffer.

## Risks

The test is intentionally timing- and CPU-count-sensitive. Single-CPU runs are weaker because reader and writer share CPU time. CPU hotplug changes after the snapshot can reduce test coverage. Reservation failures are not failures, so the test primarily catches corruption/race bugs rather than forward-progress limits.

## Test and Build Signals

Build requires KUnit and the exported-for-KUnit ringbuffer symbols. Passing output reports writer start/end counts, reader count, and completed test status with no `KUNIT_FAIL()` messages for bad records or sequence regressions. Increasing CPU count and `runtime_ms` strengthens race coverage.
