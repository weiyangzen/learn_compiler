# Research: sources/linux/fs/proc/proc_tty.c

## Purpose
Builds the `/proc/tty` subtree, lists registered TTY drivers, and provides per-driver proc registration hooks.

## Important APIs/data structures
`proc_tty_register_driver()` and `proc_tty_unregister_driver()` attach or remove `/proc/tty/driver/<driver>` entries for drivers with `ops->proc_show`. `tty_drivers_op` iterates the global `tty_drivers` list under `tty_mutex`. `proc_tty_driver` stores the restricted driver directory.

## Control flow
Initialization creates `/proc/tty`, `/proc/tty/ldisc`, `/proc/tty/driver`, `/proc/tty/ldiscs`, and `/proc/tty/drivers`. Reading `/proc/tty/drivers` emits pseudo-drivers first, then formats each registered `tty_driver`, splitting device ranges across major numbers. Driver registration creates a single-data proc entry; unregistration removes it and clears `driver->proc_entry`.

## Dependencies
Depends on TTY core lists, `tty_mutex`, line-discipline seq ops, procfs helpers, seq_file, and device-number formatting.

## Integration points
Called by `proc_root_init()` when TTY support is enabled. TTY drivers call the register/unregister hooks during their own lifecycle.

## Risks
The `/proc/tty/driver` directory is intentionally owner-only because some driver stats can leak input timing information. Register/unregister must track `driver->proc_entry` accurately to avoid stale proc files. Output format is visible to userspace.

## Test/build signals
Build requires `CONFIG_TTY`. Runtime signals include the `/proc/tty` hierarchy, correct `/proc/tty/drivers` listing with pseudo entries, restricted `tty/driver` permissions, and clean removal of per-driver entries.
