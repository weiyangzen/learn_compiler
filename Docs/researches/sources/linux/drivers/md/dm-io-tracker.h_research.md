# Research: sources/linux/drivers/md/dm-io-tracker.h

## Purpose

This header defines a small inline I/O activity tracker for Device Mapper code. It records sectors currently in flight and the jiffies timestamp when the tracked object last became idle, allowing callers to ask whether a device has been idle long enough or how long it has been idle.

## Important APIs/Data Structures

- `struct dm_io_tracker` contains a spinlock, `sector_t in_flight`, `idle_time`, and `last_update_time`.
- `dm_iot_init()` initializes the lock, clears in-flight sector accounting, sets initial idle time to zero, and stores current `jiffies` as `last_update_time`.
- `dm_iot_idle_for()` returns whether no sectors are in flight and current time is after `idle_time + j`.
- `dm_iot_idle_time()` returns `jiffies - idle_time` when idle, or zero while I/O is active.
- `dm_iot_io_begin()` adds a sector count to `in_flight`.
- `dm_iot_io_end()` subtracts a sector count and stamps `idle_time = jiffies` when the count reaches zero.

## Control Flow

- Callers initialize an embedded tracker with `dm_iot_init()`.
- Each submitted I/O calls `dm_iot_io_begin()` with its sector length before becoming visible as in flight.
- Each completion calls `dm_iot_io_end()` with the same sector length; when the final in-flight count drops to zero, the tracker records the idle transition time.
- Policy code can call `dm_iot_idle_for()` or `dm_iot_idle_time()` under internal locking to decide whether background work, teardown, or throttling should proceed.

## Dependencies

- The header depends on kernel `jiffies`, `time_after()`, spinlocks, interrupt-safe locking variants, and `sector_t`.
- It is intended for inclusion by DM implementation files rather than standalone compilation.

## Integration Points

- The tracker is suitable for DM targets or core components that need cheap activity/idle observations without owning a full request queue accounting subsystem.
- The API operates in sectors, matching the block layer and DM target conventions.
- All functions are `static inline`, so users get no separate link-time symbol; integration is source-level through this header.

## Risks

- Callers must balance `dm_iot_io_begin()` and `dm_iot_io_end()` lengths. Underflow of `in_flight` is not checked and would corrupt idle decisions.
- Zero-length completions are ignored by `dm_iot_io_end()`, so zero-length operations do not transition the tracker to idle.
- `last_update_time` is initialized but not updated by the visible helpers except initialization, so consumers should not infer more than the helper API exposes.
- Because accounting is sector-count based rather than per-I/O counted, overlapping or partially completed operations must report exact lengths.

## Test/Build Signals

- Build signal: any including DM file must have required kernel types visible and should compile without an out-of-line object.
- Unit-style coverage should initialize a tracker, begin and end multiple sector counts, confirm idle time remains zero while active, and confirm `idle_time` updates only when the final in-flight sectors complete.
- Concurrency tests should exercise begin/end and idle queries from interrupt-capable contexts because the implementation uses irq-safe spinlock variants.
