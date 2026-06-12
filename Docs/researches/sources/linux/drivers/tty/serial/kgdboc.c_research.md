# Research: sources/linux/drivers/tty/serial/kgdboc.c

## Purpose
This file implements KGDB over console/tty polling. It parses `kgdboc=` style configuration strings, finds a polling tty driver and optional matching console, registers `struct kgdb_io` callbacks, supports optional KDB keyboard input, and provides built-in early-console KGDB support.

## Important APIs and Data Structures
Important globals are `config`, `configured`, `config_mutex`, `kgdboc_io_ops`, `kgdb_tty_driver`, `kgdb_tty_line`, and the synthetic `kgdboc` platform device. With `CONFIG_KDB_KEYBOARD`, `kgdboc_reset_handler`, irq work, and workqueue state reset keyboards after debugger exit. With built-in serial console KGDB, `kgdboc_earlycon_io_ops`, `earlycon_orig_exit`, and early parameters handle boot console adoption.

## Control Flow
Module init registers a platform driver and a singleton platform device, then probe calls `configure_kgdboc()`. Configuration handles empty strings, optional `kms,`, optional `kbd` or `kdb`, then resolves a polling tty driver through `tty_find_polling_driver()`. If found, it scans consoles under console locking to associate `kgdb_io.cons`, then registers KGDB I/O. Parameter updates reject changes while KGDB is connected, clean up old registration, copy the new string, and reconfigure. Exception callbacks enter and leave graphical console debug mode when requested and balance module references around active debugger sessions.

## Dependencies
The file depends on KGDB/KDB core APIs, tty polling operations, console list locking and SRCU traversal, input subsystem hooks for keyboard reset, platform device infrastructure, module parameters, and early parameter parsing. Early-console support requires the driver to be built in with serial console KGDB support.

## Integration Points
KGDB calls the `read_char`, `write_char`, `pre_exception`, `post_exception`, and early `deinit` callbacks. Serial drivers integrate by exposing `poll_get_char` and `poll_put_char` operations. Users configure the path through kernel command line options, `ekgdboc`, `kgdboc_earlycon`, or the writable `kgdboc` module parameter.

## Risks
Configuration is global and singleton, so concurrent or repeated reconfiguration depends on `config_mutex` and refuses active KGDB sessions. Invalid command-line configuration is intentionally retained for deferred probe, while sysfs configuration clears on failure, which can surprise automation. Early-console trapping defers a boot console `exit()` callback and must restore it correctly to avoid stale console state. Keyboard reset runs through irq work then process-context work because debugger exit may occur from NMI-like context.

## Test and Build Signals
Build coverage requires KGDB, console polling support in the target serial driver, and optional KDB keyboard or early console configurations. Runtime signals include successful `kgdb_register_io_module()`, deferred probe when the tty is not yet ready, working `poll_get_char`/`poll_put_char` over the selected serial line, safe parameter rejection during active sessions, and early KGDB logging that either finds a boot console immediately or retries at console init.
