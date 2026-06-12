# Research: sources/linux/kernel/irq/debugfs.c

## Purpose
Exposes IRQ descriptor, irq_data, irq_chip, affinity, and domain internals through debugfs for low-level IRQ debugging, and provides a debugfs-triggerable interrupt injection hook.

## Important APIs/data structures
Public functions are `irq_debug_show_bits()`, `irq_debugfs_copy_devname()`, and `irq_add_debugfs_entry()`. Local state includes `irq_dir`, bit descriptor tables for chip flags, irq_data state, descriptor status flags, and internal descriptor state. File operations are `dfs_irq_ops`.

## Control flow
`irq_debugfs_init()` creates the top-level `irq` debugfs directory and asks irqdomain code to add domain debugfs entries. `irq_add_debugfs_entry()` creates one file per IRQ descriptor. Opening a file uses `single_open()` and `irq_debug_show()` to print handler, device, status, state, depth, wake depth, masks, chip data, domain data, and parent hierarchy. Writing `trigger` calls `irq_inject_interrupt()` for that descriptor.

## Dependencies
Depends on `CONFIG_GENERIC_IRQ_DEBUGFS`, debugfs, seq_file, user copy helpers, irqdomain, cpumasks, descriptor locks, and internal state helpers from `internals.h`.

## Integration points
Called from descriptor allocation/removal in `irqdesc.c`; device names are copied by IRQ setup paths for later display. `GENERIC_IRQ_DEBUGFS` selects interrupt injection support in Kconfig.

## Risks
Debugfs exposes internal implementation state and is intended for developers. Device name storage is dynamically allocated and must be freed by `irq_remove_debugfs_entry()`. Injection writes must be treated as privileged debugging actions.

## Test/build signals
Build requires `DEBUG_FS` and `GENERIC_IRQ_DEBUGFS`. Runtime signals include `/sys/kernel/debug/irq/irqs/<irq>` entries, readable bit/state output, optional domain output, and successful or error-returning `trigger` writes.
