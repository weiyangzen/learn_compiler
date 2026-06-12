# Research: sources/linux/drivers/tty/hvc/hvc_console.h

## Purpose
This header defines the shared contract between the generic HVC core and low-level hypervisor console backends. It provides the common HVC state structure, backend operation table, exported registration/removal functions, polling hooks, resize helper, and default IRQ notifier declarations.

## Important APIs/data structures
`struct hvc_struct` embeds a `tty_port`, per-device spinlock, tty index, output buffer accounting, vterm number, backend `hv_ops`, IRQ state, window size, resize work, list link, and flexible output buffer. `struct hv_ops` defines backend callbacks: `get_chars`, `put_chars`, optional `flush`, notifier lifecycle callbacks, modem-control operations, and DTR/RTS handling. Constants include `MAX_NR_HVC_CONSOLES` and `HVC_ALLOC_TTY_ADAPTERS`.

## Control flow
Backends first advertise early console candidates with `hvc_instantiate()`, then allocate runtime tty devices with `hvc_alloc()`. During tty operations the core invokes `hv_ops`; backends notify available data with `hvc_poll()`/`hvc_kick()`. Window-size changes can be scheduled with `hvc_resize()`.

## Dependencies
The header depends on `linux/kref.h`, `linux/tty.h`, and `linux/spinlock.h`. It conditionally integrates with `asm/xmon.h` for `cpus_are_in_xmon()` on SMP XMON builds.

## Integration points
All HVC backend files in this group include this header. `hvc_irq.c` implements the default IRQ notifier functions declared here, while raw, OPAL, VIO, RTAS, SBI, Xen, DCC, UDBG, and IUCV backends provide `hv_ops` instances.

## Risks
The flexible array output buffer requires callers to pass a valid `outbuf_size` to `hvc_alloc()`. `hv_ops` callbacks are invoked under core locking in several paths, so backend implementations must respect sleeping and locking expectations.

## Test/build signals
Compile success validates agreement between every backend's `hv_ops` initializers and the shared structure. Runtime signals are successful HVC device allocation, callback invocation, and absence of lockdep or tty reference warnings during open, close, poll, resize, and remove.
