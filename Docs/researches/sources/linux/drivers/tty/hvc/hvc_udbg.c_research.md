# Research: sources/linux/drivers/tty/hvc/hvc_udbg.c

## Purpose
This file adapts the PowerPC `udbg` debug console hooks into an HVC backend. It is a small bridge that lets existing low-level debug put/get callbacks appear as an `hvc` console and tty.

## Important APIs/data structures
The only persistent device pointer is `hvc_udbg_dev`. `hvc_udbg_ops` provides `hvc_udbg_put()` and `hvc_udbg_get()` as `hv_ops` callbacks. These callbacks delegate to global `udbg_putc` and `udbg_getc_poll`.

## Control flow
`hvc_udbg_console_init()` checks `udbg_putc`, instantiates HVC device 0, and adds preferred console `hvc0`. `hvc_udbg_init()` later allocates the tty device with `hvc_alloc()`. Writes loop while `udbg_putc` exists; reads poll until `udbg_getc_poll` returns `-1` or the requested count is met.

## Dependencies
It depends on `asm/udbg.h`, Linux console/init/error headers, IRQ declarations, and the HVC core.

## Integration points
The backend is useful when another platform file has already installed `udbg` callbacks. It provides no IRQ notification, modem control, or flush integration, so the HVC core polls it.

## Risks
If `udbg_putc` disappears or is never installed, initialization returns `-ENODEV`. Input is unavailable when `udbg_getc_poll` is missing. `BUG_ON(hvc_udbg_dev)` assumes a single instance.

## Test/build signals
Runtime signals include successful preferred console setup when `udbg_putc` is present, creation of `/dev/hvc0`, debug-console output through `udbg_putc`, and no registration when no udbg backend exists.
