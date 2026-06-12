# Research: sources/linux/drivers/char/lp.c

## Purpose
Implements the classic Linux parallel-printer character driver on top of the parport subsystem. It handles device enumeration, printer claiming, compatibility-mode writes, optional reads/ioctls, timeouts, and optional line-printer console support.

## Important APIs/data structures
- Global device table: `lp_table[LP_NO]`, `port_num[]`, `lp_class`, and `lp_driver`.
- Core I/O path: `lp_write()`, `lp_wait_ready()`, `lp_check_status()`, `lp_error()`, `lp_reset()`.
- Userspace control path: `lp_open()`, `lp_release()`, `lp_ioctl()`, `lp_do_ioctl()`, timeout setters, and optional `lp_read()`.
- Parport integration: `lp_attach()`, `lp_detach()`, `lp_register()`, `lp_preempt()`, `lp_claim_parport_or_block()`, `lp_release_parport()`.
- Optional console path: `lp_console_write()` and `lpcons`.

## Control flow
- Module init initializes all `lp_table` slots, registers the `lp` character major and printer class, then registers as a parport driver.
- Parport attach either auto-binds printer-class ports or honors explicit module/boot parameters, calling `lp_register()` for each accepted port.
- `lp_write()` copies user data into a kernel buffer, negotiates compatibility mode as needed, waits for the printer to become ready, and writes through parport operations with timeout/error handling.
- Ioctls expose status, reset, flags, and timeout control; open/release coordinate claiming, mode negotiation, and exclusivity.
- Detach tears down device nodes and parport registrations; module exit unregisters the parport driver, class, and character major.

## Dependencies
- Linux parport subsystem, printer uapi from `<linux/lp.h>`, character-device and class infrastructure, and optional compat/io console support.

## Integration points
- Exposes `/dev/lp*` printer devices to userspace.
- Uses the generic parport abstraction rather than direct ISA register access.
- Optional `CONFIG_LP_CONSOLE` path integrates the first printer as a kernel console.

## Risks
- The write path still has to cope with very old printer handshake quirks and different readiness/error semantics.
- Device assignment can vary between auto-binding and explicit parameter binding, which affects stable naming.
- The driver mixes polling and interrupt-driven behavior depending on parport capabilities.

## Test/build signals
- Build signals include `module_param_array(parport, ...)`, `module_param(reset, ...)`, `lp_init_module()`, `lp_cleanup_module()`, and optional `CONFIG_PARPORT_1284`, `CONFIG_COMPAT`, and `CONFIG_LP_CONSOLE` paths.
- Runtime signals include `/dev/lp*` nodes, `LP*` ioctls, printer status logs such as out-of-paper/off-line/on-fire, and a boot-time message when no printer devices are found.
