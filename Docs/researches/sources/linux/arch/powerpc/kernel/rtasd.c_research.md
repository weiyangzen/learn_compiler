# Research: sources/linux/arch/powerpc/kernel/rtasd.c

## Purpose
This file implements the in-kernel RTAS event scanner and error-log transport. It polls firmware for RTAS events, mirrors logs into NVRAM and an internal ring buffer, and exposes a proc reader for userspace consumers.

## Important APIs/Data Structures
- `pSeries_log_error()`: central logging entry point for RTAS error records.
- Delayed work `event_scan_work` and helpers `do_event_scan()` / `rtas_event_scan()`.
- `rtas_log_buf`, `rtas_log_start`, and `rtas_log_size`: ring-buffer state for procfs readers.
- `logdata[RTAS_ERROR_LOG_MAX]`: statically allocated low-memory buffer used for firmware event scans.
- `rtas_cancel_event_scan()`: exported cancellation hook used by the flash-update path.

## Control Flow
- `rtas_event_scan_init()` checks machine type, resolves the `event-scan` token and scan rate, allocates the ring buffer, and starts delayed work.
- `start_event_scan()` first retrieves any NVRAM-stored boot error, then schedules the first scan on an online CPU.
- `rtas_event_scan()` runs `do_event_scan()`, rotates scanning across CPUs, adjusts delay after the first pass, and optionally enables surveillance.
- `do_event_scan()` repeatedly calls RTAS `event-scan` until the firmware stops returning new events; non-PRRN events are logged through `pSeries_log_error()`.
- `rtas_log_read()` blocks until a record exists, copies the oldest ring-buffer entry to user space, and clears the NVRAM error once userspace has drained prior records.

## Dependencies
- RTAS core helpers and tokens from `rtas.c`.
- NVRAM read/write/clear routines on PPC64.
- Workqueues, procfs, wait queues, vmalloc, and CPU topology helpers.

## Integration Points
- `rtas.c` uses the generic RTAS error-log path that lands in `pSeries_log_error()`.
- `rtas_flash.c` calls `rtas_cancel_event_scan()` to avoid event-scan interference during firmware flashing.
- User space consumes `/proc/powerpc/rtas/error_log`.

## Risks
- Logging is disabled after fatal conditions, which changes procfs behavior and can hide later events.
- Buffer sizing depends on firmware-reported RTAS error-log length and a fixed ring depth.
- The whole facility is machine-type-specific and silently unavailable on non-`pseries`/`chrp` systems.

## Test/Build Signals
- `arch_initcall(rtas_event_scan_init)` creates the backend before `__initcall(rtas_init)` creates the proc entry.
- Boot parameters `surveillance=` and `rtasmsgs=` alter runtime behavior.
- There are no direct tests; working event delivery and readable proc output are the observable signals.
