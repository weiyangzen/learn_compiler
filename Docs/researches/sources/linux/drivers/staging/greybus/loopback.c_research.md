# Research: sources/linux/drivers/staging/greybus/loopback.c

## Purpose
`loopback.c` implements a Greybus loopback test driver. It can act as a loopback responder and as a load generator, exposing sysfs and debugfs controls/statistics for latency, throughput, requests per second, timeout behavior, and async outstanding operations.

## Important APIs/Data Structures
- `struct gb_loopback_stats` tracks min, max, sum, and count.
- `struct gb_loopback_device` holds global debugfs root, active count, max payload size, lock, and wait queue.
- `struct gb_loopback` stores per-connection state: connection, debugfs file, latency FIFO, worker thread, wait queues, stats, test parameters, timeout counters, and async operation count.
- `struct gb_loopback_async_operation` links async Greybus operations to timestamps and completion validators.
- Sysfs attributes are generated for test controls and stats; debugfs exposes raw latency samples.

## Control Flow
Module init creates debugfs root, registers class `gb_loopback`, and registers the Greybus loopback driver. Probe requires one loopback CPort, creates/enables a connection, computes max payload size once, creates debugfs/sysfs devices, allocates a latency FIFO, starts a kthread, enables latency tags, and drops runtime PM. The worker sleeps until `type` is set, then repeatedly sends ping, transfer, or sink operations synchronously or asynchronously until `iteration_max` is reached or stopped. Async completions validate data, update stats, decrement outstanding count, and wake waiters. Incoming loopback transfer requests allocate an echo response. Disconnect disables the connection, stops the worker, frees FIFO/debugfs, waits for async completion, unregisters the device, destroys the connection, and frees state.

## Dependencies
- Greybus operations, latency tags, runtime PM, and protocol structs.
- Linux kthread, wait queues, kfifo, debugfs, class/device, IDA, atomics, mutexes, spinlocks, and time helpers.

## Integration Points
- Registers as Greybus driver `loopback` for `GREYBUS_CLASS_LOOPBACK`.
- Exposes class devices `gb_loopback%d` with sysfs controls and stats.
- Exposes debugfs files under `gb_loopback/raw_latency_<bundle-dev>`.

## Risks
- The generated sysfs store macros mutate test parameters and reset stats while a worker may be active; mutexes protect local state but test semantics can change mid-run.
- Async mode must carefully pair outstanding operation increments/decrements; disconnect disables the connection before waiting.
- Debugfs latency reads drain the FIFO and return `-EAGAIN` when empty.
- `gb_dev.size_max` is global and based on the first connection's payload limit.

## Test/Build Signals
- Build requires debugfs, kfifo, kthread, Greybus loopback protocol definitions, and PM runtime.
- Runtime tests should cover sync/async ping/transfer/sink, data mismatch detection, sysfs parameter clamping, finite and infinite iterations, timeout counters, debugfs latency drain, and disconnect during outstanding async operations.
