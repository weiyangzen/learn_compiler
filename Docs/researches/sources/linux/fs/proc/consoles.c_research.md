# Research: sources/linux/fs/proc/consoles.c

## Purpose
`consoles.c` implements `/proc/consoles`, a seq_file view of registered kernel consoles, their capabilities, flags, and associated device numbers.

## Important APIs/Data Structures
The file defines `show_console_dev()`, seq iteration callbacks `c_start()`, `c_next()`, `c_stop()`, `consoles_op`, and `proc_consoles_init()`. It uses `struct console`, console flags such as `CON_ENABLED`, `CON_CONSDEV`, `CON_BOOT`, `CON_NBCON`, `CON_PRINTBUFFER`, `CON_BRL`, and `CON_ANYTIME`, and `struct tty_driver` for device-number derivation.

## Control Flow
`proc_consoles_init()` registers a seq proc entry named `consoles`. Iteration begins by taking `console_list_lock()` in `c_start()`, walking to the requested offset, moving through the console hlist in `c_next()`, and releasing the lock in `c_stop()`. For each console, `show_console_dev()` optionally calls the console `device()` callback under `console_lock()`, formats read/write/unblank capability characters, formats flag letters, and appends major/minor information when available.

## Dependencies
This file depends on console core locking, tty driver metadata, procfs, and seq_file. It deliberately uses `console_list_lock()` rather than SRCU because the seq callback path has no storage for an SRCU cookie.

## Integration Points
The proc entry is root-level and built from the proc Makefile. It exposes console core state to userspace diagnostics and complements other printk/TTY proc interfaces.

## Risks
Locking is the central risk. Console list traversal must remain serialized with registration/unregistration, and `device()` callbacks are serialized under `console_lock()` because they may inspect mutable console state. Formatting must stay consistent because tools may parse the flags and device columns.

## Test/Build Signals
Build signals require console and TTY headers in a procfs build. Runtime signals include `/proc/consoles` listing active consoles, stable output during console registration changes, correct flag characters, and valid major/minor numbers for consoles backed by tty drivers.
