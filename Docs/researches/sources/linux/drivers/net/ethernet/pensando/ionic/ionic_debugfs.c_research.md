# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_debugfs.c

## Purpose
`ionic_debugfs.c` creates optional debugfs inspection nodes for Ionic devices, LIFs, queues, completion queues, interrupts, notify blocks, and RX filters when `CONFIG_DEBUG_FS` is enabled.

## Important APIs/Data Structures
The root dentry is `ionic_dir`. Public functions include `ionic_debugfs_create()`, `ionic_debugfs_destroy()`, `ionic_debugfs_add_dev()`, `ionic_debugfs_del_dev()`, `ionic_debugfs_add_ident()`, `ionic_debugfs_add_sizes()`, `ionic_debugfs_add_qcq()`, `ionic_debugfs_add_lif()`, `ionic_debugfs_del_lif()`, and `ionic_debugfs_del_qcq()`. Seq-file show helpers include `identity_show()`, `q_tail_show()`, `q_head_show()`, `cq_tail_show()`, `netdev_show()`, and `lif_filters_show()`. `intr_ctrl_regs[]` describes interrupt control register fields for debugfs regsets.

## Control Flow
Driver/module setup creates the top-level `ionic` debugfs directory. PCI setup adds a per-device directory named from `ionic_bus_info()`, then identity and sizing files as firmware information becomes available. LIF setup adds a LIF directory with netdev and filter files. Queue allocation adds a QCQ directory, nested `q` and `cq` directories, descriptor blobs, optional SG descriptor blobs, optional interrupt register files, and optional notify-block fields. Delete helpers remove directory subtrees recursively.

## Dependencies
This file depends on Linux debugfs, seq_file show-attribute helpers, PCI/netdevice headers, and Ionic core/LIF/RX-filter structures. It is compiled into the module unconditionally by the Makefile, but its content is guarded by `#ifdef CONFIG_DEBUG_FS`.

## Integration Points
`ionic_bus_pci.c` adds/removes device debugfs entries during setup, remove, and reset. LIF and QCQ allocation paths call the LIF/QCQ add/delete functions. The debugfs filter dump traverses `lif->rx_filters`, so it integrates with RX filter management and locking.

## Risks
Debugfs files expose live driver memory, including descriptor blobs, while queues and filters can change; teardown ordering must remove entries before backing memory is freed. `devm_kzalloc()` allocations for blob wrappers are tied to the device, not individual debugfs file lifetime. `lif_filters_show()` must hold the RX filter lock while traversing hlist entries to avoid use-after-free. Debugfs is optional, so callers must tolerate no-op stubs through the header.

## Test/Build Signals
With `CONFIG_DEBUG_FS=y`, expected runtime signals are `/sys/kernel/debug/ionic/<bus>/` entries for identity/sizes/LIF/QCQ state, readable descriptor blobs, and stable filter dumps under RX mode changes. With debugfs disabled, the driver should build and run with all debugfs calls compiled out via stubs.
