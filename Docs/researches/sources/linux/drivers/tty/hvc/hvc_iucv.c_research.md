# Research: sources/linux/drivers/tty/hvc/hvc_iucv.c

## Purpose
This file implements z/VM IUCV-backed HVC terminals. It maps IUCV path callbacks and messages into the HVC `get_chars`/`put_chars` model, supports multiple HVC IUCV lines, optional console use, sysfs state reporting, and a z/VM user ID allow filter.

## Important APIs/data structures
`struct hvc_iucv_private` owns one terminal's HVC pointer, EBCDIC service name, IUCV state, tty state, path pointer, send page, delayed send work, wait queue, input/output message queues, and sysfs device. `struct iucv_tty_msg` is the message wire format. `struct iucv_tty_buffer` wraps queued IUCV messages and payload buffers. `hvc_iucv_ops` is the `hv_ops` implementation.

## Control flow
Initialization validates `hvc_iucv=` and z/VM environment, builds the optional VMID filter, creates a slab cache/mempool, instantiates console index 0, allocates configured HVC IUCV devices, and registers an IUCV handler. IUCV path-pending callbacks match service names or wildcard requests, enforce the allow filter, accept one path per terminal, and schedule send flushes. Incoming messages are queued by callback and drained later by `hvc_iucv_get_chars()`. Writes append to a per-device send buffer and delayed work sends complete IUCV messages.

## Dependencies
The file depends on z/VM/IUCV APIs from `net/iucv/iucv.h`, EBCDIC conversion helpers, mempool/slab allocation, device/sysfs APIs, workqueues, wait queues, and the HVC core.

## Integration points
It integrates with HVC through `hvc_instantiate()`, `hvc_alloc()`, and `hv_ops` notifier/DTR callbacks. It registers IUCV device attributes `termid`, `state`, and `peer`, and exposes `hvc_iucv_allow` as a core parameter.

## Risks
Correctness depends on IUCV path state transitions: `DISCONN`, `CONNECTED`, and `SEVERED` map to ignored writes, normal operation, or HVC hangup. Queue cleanup must handle completions, tty close, hangup, and console special cases without double-freeing messages. The VMID filter uses fixed 8-byte entries and wildcard matching, so parsing and EBCDIC/ASCII conversion mistakes can affect access control.

## Test/build signals
Build coverage requires s390 z/VM IUCV support. Runtime signals include `hvc_iucv%d` device registration, sysfs attribute reads, accepted/refused IUCV connection logs, HVC tty hangup on severed paths, successful window-size messages through `__hvc_resize()`, and correct cleanup on failed init.
