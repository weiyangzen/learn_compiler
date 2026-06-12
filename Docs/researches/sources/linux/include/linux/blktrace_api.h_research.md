# Research: sources/linux/include/linux/blktrace_api.h

## Purpose
`blktrace_api.h` exposes the kernel API for block I/O tracing. It declares trace state, setup/start/stop/remove hooks, trace message helpers, driver-data injection, compat setup layout, and request field helpers used when emitting trace events.

## Important APIs/Data Structures
- `struct blk_trace`: trace version/state, relay channel, per-CPU sequence and message buffers, action mask, LBA range, PID/device filters, debug directory, running list, and dropped counter.
- Trace control: `blk_trace_ioctl()`, `blk_trace_shutdown()`, `blk_trace_setup()`, `blk_trace_startstop()`, `blk_trace_remove()`.
- Message/data helpers: `__blk_trace_note_message()`, `blk_add_cgroup_trace_msg()`, `blk_add_trace_msg()`, `blk_trace_note_message_enabled()`, `blk_add_driver_data()`.
- Compat layout: `struct compat_blk_user_trace_setup` and `BLKTRACESETUP32`.
- Formatting helpers: `blk_fill_rwbs()`, `blk_rq_trace_sector()`, and `blk_rq_trace_nr_sectors()`.

## Control Flow
With `CONFIG_BLK_DEV_IO_TRACE`, trace setup initializes relay-backed tracing and attaches `struct blk_trace` to a request queue. Message macros acquire RCU read-side protection, dereference `q->blk_trace`, and emit only when tracing is active. Without tracing support, control APIs return `-ENOTTY` and message helpers compile to no-ops. Request trace helpers suppress sector counts for passthrough requests.

## Dependencies
It includes `linux/blk-mq.h`, `linux/relay.h`, `linux/compat.h`, UAPI blktrace definitions, `linux/list.h`, and `linux/blk_types.h`. It depends on RCU, relayfs, cgroup CSS pointers, request queues, and request helpers.

## Integration Points
`struct request_queue` in `blkdev.h` has a `blk_trace` pointer under tracing configuration. `blk-mq.h` supplies request sector and passthrough helpers. Userspace tracing tools interact through the UAPI ioctl definitions included here.

## Risks
Tracing runs in hot I/O paths, so message formatting and RCU access must remain lightweight. Filters by action mask, LBA, PID, and device need to be interpreted consistently with userspace. Disabled builds must keep no-op behavior so callers do not need extensive `#ifdef`s.

## Test/Build Signals
Build with and without `CONFIG_BLK_DEV_IO_TRACE`, and with `CONFIG_COMPAT` for the 32-bit setup ioctl. Runtime signals include successful trace setup/start/stop/remove, nonzero trace records for real I/O, dropped-count accounting under load, and correct no-op behavior when tracing is disabled.
