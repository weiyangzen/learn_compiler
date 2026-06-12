# Research: sources/linux/rust/kernel/io/poll.rs

## Purpose
This file implements Rust equivalents of kernel I/O polling helpers. It repeatedly runs an operation until a condition succeeds, an operation error occurs, or a timeout/retry limit is reached.

## Important APIs and Data Structures
- `read_poll_timeout(op, cond, sleep_delta, timeout_delta)` is for non-atomic contexts and may sleep.
- `read_poll_timeout_atomic(op, cond, delay_delta, retry)` is for atomic/busy-wait contexts.
- Both APIs return the successful operation value or a kernel `Error`.

## Control Flow
The sleepable function records a monotonic start time, calls `might_sleep`, loops over `op`, checks `cond`, checks elapsed timeout, optionally calls `fsleep`, and always calls `cpu_relax`. The atomic function loops a fixed number of retries, running `op`, checking `cond`, optionally `udelay`ing, and relaxing the CPU. Operation errors propagate immediately; timeout paths return `ETIMEDOUT`.

## Dependencies
The file depends on the prelude for `Result`/errno, `cpu_relax`, `might_sleep`, `fsleep`, `udelay`, `Delta`, `Instant`, and `Monotonic`.

## Integration Points
Drivers waiting for hardware register bits can use these helpers with closures that call `Io::try_read*` or other fallible status reads. The explicit split between sleepable and atomic variants helps static checking and human review of context suitability.

## Risks
Timeout precision depends on `Delta`, scheduler behavior, and the delay functions. `read_poll_timeout` checks timeout after each operation, so it may perform one read after timeout has technically elapsed. Atomic polling can burn CPU if retry/delay values are too high or delay is zero. The condition closure receives a reference and must not retain it.

## Test/Build Signals
Documentation examples show polling MMIO status registers. Build signals include successful use of kernel time/delay abstractions and `#[track_caller]` diagnostics for the sleepable helper.
