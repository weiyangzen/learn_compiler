# Research: sources/linux/drivers/s390/char/sclp_vt220.c

## Purpose
`sclp_vt220.c` implements the SCLP-backed VT220 terminal for s390. It exposes a raw system TTY named `ttysclp`, optionally registers it as a console, buffers outbound terminal data into SCLP event buffers, and delivers inbound VT220 session data into the Linux TTY flip buffer.

## Important APIs/Data Structures
The main request state is `struct sclp_vt220_request`, which embeds `struct sclp_req`, retry state, and a list node. `struct sclp_vt220_sccb` describes the SCCB header plus VT220 event buffer header stored at the beginning of each page. Global queues split empty pages from pending outbound requests with `sclp_vt220_empty`, `sclp_vt220_outqueue`, `sclp_vt220_current_request`, and `sclp_vt220_queue_running`.

Important APIs are the TTY operations in `sclp_vt220_ops`, SCLP registration through `sclp_register()`, outbound submission through `sclp_add_request()`, input callbacks via `sclp_vt220_receiver_fn()`, and optional console hooks through `struct console sclp_vt220_console`.

## Control Flow
Initialization allocates a single TTY driver, initializes a shared `tty_port`, allocates DMA-capable page buffers, registers an SCLP send mask, registers the TTY driver, and then registers the SCLP input receiver. Console initialization shares the same low-level buffer setup and adds panic/reboot notifiers so buffered console output is flushed late during shutdown paths.

Writes enter through TTY `write` or `put_char`, call `__sclp_vt220_write()`, reserve an empty page if needed, append bytes into the current SCCB, optionally converts line feeds for console output, and schedules a short timer to coalesce output. `sclp_vt220_emit_current()` moves the filled request to the outqueue and starts the first SCLP request if the queue is idle. Completion runs `sclp_vt220_callback()`, retries selected equipment-check response codes, returns the page to the empty list, and starts the next queued request.

Inbound SCLP VT220 events are decoded as session start/end or session data. Data events skip the leading type byte, feed characters to the TTY flip buffer, and optionally interpret `CTRL-O` plus the next byte as magic SysRq input.

## Dependencies
This file depends on the local SCLP core (`sclp.h`), SCLP event masks and SCCB definitions, Linux TTY/console APIs, timers, spinlocks, panic and reboot notifier chains, optional magic SysRq support, and `ctrlchar.h` for terminal control integration.

## Integration Points
The registered TTY appears as `ttysclp0` using `TTY_MAJOR` minor 65. SCLP send and receive registration connects this terminal to firmware event buffers. The optional console path connects printk output to the same outbound queue. `tty_port_tty_wakeup()` and flip-buffer pushes integrate the device with line disciplines and userspace readers.

## Risks
Output queue state is shared across TTY and console paths and protected by `sclp_vt220_lock`; regressions can deadlock console output or lose buffers. Panic/reboot flushing avoids taking the lock if already held, so output may be skipped in some atomic contexts. The page layout places the request metadata at the end of the same page as the SCCB; size calculations must remain correct. Dropping buffers depends on the global `sclp_console_drop` policy and can intentionally lose older output under pressure. Input session bytes are trusted to match the VT220 event format.

## Test/Build Signals
Build coverage requires s390 SCLP, TTY, and optional `CONFIG_SCLP_VT220_CONSOLE` paths. Runtime signals include `ttysclp0` registration, successful SCLP send/receive mask registration, terminal writes reaching the SCLP console, input appearing through the TTY line discipline, write-room accounting decreasing and recovering as pages complete, and console output flushing during panic or reboot tests.
