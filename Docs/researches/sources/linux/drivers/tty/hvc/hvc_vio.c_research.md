# Research: sources/linux/drivers/tty/hvc/hvc_vio.c

## Purpose
This file implements the pSeries VIO HVC backend for virtual terminal devices. It supports raw `hvterm1` terminals and HVSI `hvterm-protocol` terminals, including early console discovery from the device tree and `udbg` integration.

## Important APIs/data structures
`struct hvterm_priv` stores the hypervisor term number, protocol, reusable `hvsi_priv`, a small raw input buffer, and a buffer lock. `hvterm_raw_ops` maps HVC to `hvc_get_chars()`/`hvc_put_chars()`; `hvterm_hvsi_ops` wraps `hvsilib_*` and IRQ notifier callbacks. `hvterm_privs[]` maps HVC tty indices to private terminal state.

## Control flow
`hvc_vio_init_early()` identifies `/chosen/stdout` vty, initializes the boot private object, optionally performs HVSI establishment, installs `udbg` callbacks, adds preferred `hvc0`, and calls `hvc_instantiate()`. The VIO probe path picks raw or HVSI protocol from device-tree compatibility, reuses the boot console if appropriate, allocates private state otherwise, initializes HVSI state, and calls `hvc_alloc()` with the VIO IRQ.

## Dependencies
It depends on PowerPC hypervisor console calls, VIO bus APIs, Open Firmware helpers, machine/debug hooks, `asm/hvsi.h`, `asm/udbg.h`, and the HVC core.

## Integration points
It is a VIO driver named `hvc_console` with IDs for `hvterm1` and `hvterm-protocol`. It uses `hvc_irq.c` notifier helpers for interrupt-backed HVC and `hvsi_lib.c` for HVSI packet handling.

## Risks
The raw read path contains a workaround for a hypervisor null-after-carriage-return issue, so buffer compaction must remain correct. The raw put path requires a sufficiently large buffer for the hypercall, which early debug handles with a bounce buffer. Boot-console reuse depends on matching unit addresses.

## Test/build signals
Runtime signals include VIO probe success, `hvc` tty allocation, preferred console selection when no explicit console is present, `udbg` availability, IRQ notifier registration, and working raw or HVSI terminal I/O.
