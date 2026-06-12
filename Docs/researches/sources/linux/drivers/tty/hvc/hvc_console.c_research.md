# Research: sources/linux/drivers/tty/hvc/hvc_console.c

## Purpose
This file is the generic hypervisor virtual console core. It registers the `hvc` console and tty driver, tracks active `hvc_struct` instances, multiplexes early console output and normal tty traffic, and delegates hardware-specific I/O through `struct hv_ops`.

## Important APIs/data structures
The exported APIs are `hvc_instantiate()`, `hvc_alloc()`, `hvc_remove()`, `hvc_poll()`, `hvc_kick()`, and `__hvc_resize()`. The central state is `struct hvc_struct`, whose lifetime is tied to `tty_port` references and whose backend behavior is supplied by `hv_ops`. `vtermnos[]` and `cons_ops[]` reserve early console slots; `hvc_structs` is the runtime device list.

## Control flow
`hvc_console_init()` registers the console early. Backend drivers call `hvc_instantiate()` for early console discovery and `hvc_alloc()` for tty devices. Tty open installs the port, asks the backend to add notification, raises DTR/RTS when appropriate, and kicks `khvcd`. Writes buffer into `hp->outbuf` and call `hvc_push()`. `khvcd()` repeatedly calls `__hvc_poll()` to drain output, fetch input through `get_chars`, push flip buffers, and back off when idle.

## Dependencies
It depends on Linux console, tty, kthread, spinlock, list, sysrq, freezer, and serial-core facilities. It depends on low-level backends only through `hv_ops`.

## Integration points
Platform files in this directory implement `hv_ops` and register through `hvc_instantiate()`/`hvc_alloc()`. `notifier_add`/`notifier_del` can plug in IRQ-driven behavior; otherwise the core polls.

## Risks
The code is lock-sensitive: it mixes `hvc_structs_mutex`, per-port locks, per-HVC spinlocks, tty refs, work cancellation, and console locking. Backend `put_chars` returning partial writes or `-EAGAIN` affects close latency and wakeups. `hvc_write_room()` must stay consistent with actual buffering guarantees.

## Test/build signals
Build coverage requires `CONFIG_HVC_DRIVER`-style users that compile this core plus at least one backend. Runtime signals include `/dev/hvc*` creation, console registration, `khvcd` thread creation, successful tty open/close, input delivery through flip buffers, and hangup on backend `-EPIPE`.
