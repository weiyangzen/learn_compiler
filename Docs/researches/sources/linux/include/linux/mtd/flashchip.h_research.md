# Research: sources/linux/include/linux/mtd/flashchip.h

## Purpose
Defines the shared state model used by parallel flash chip drivers to serialize erase, write, suspend, XIP, and partition contention.

## Important APIs/data structures
`flstate_t` enumerates flash states from ready/query through erase, write, suspend, OTP, power management, NAND/OneNAND-derived states, and shutdown. `struct flchip` stores chip offset, current/old state, suspend flags, in-progress block tracking, wait queue, operation timing estimates, a mutex, and private data. `struct flchip_shared` coordinates erase/write ownership when several logical chips or partitions share the same physical chip.

Local declaration scan: 1 macros, 6 struct declarations, 0 enum declarations. Notable declarations include structs `flchip`, `mutex`, `flchip_shared`, `mutex`, `flchip`, `flchip`.

## Control flow
Chip drivers transition `struct flchip.state` under the mutex, sleep on `wq` while another operation owns the chip, and update timing fields as write/erase operations complete. Shared-chip users take `flchip_shared.lock` before assigning `writing` or `erasing` ownership.

## Dependencies
Includes `linux/sched.h`, `linux/mutex.h`, and `linux/wait.h` for locking and wait queues. Direct include scan: `<linux/sched.h>`, `<linux/mutex.h>`, `<linux/wait.h>`.

## Integration points
Used by CFI, JEDEC, and map-based NOR drivers that expose `struct mtd_info` while keeping per-chip concurrency independent from the MTD device and partition layout.

## Risks
Incorrect state transitions can deadlock waiters, break erase/write suspend handling, or allow concurrent operations on the same physical silicon. Timing fields are estimates, so polling and timeout code must treat them conservatively.

## Test/build signals
Builds with map/NOR drivers are the main compile signal. Runtime signals include stress tests with concurrent partition access, suspend/resume during erase or write, and clean wait-queue wakeups after state changes.
