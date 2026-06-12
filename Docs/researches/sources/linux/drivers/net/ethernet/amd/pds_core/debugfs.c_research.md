# Research: sources/linux/drivers/net/ethernet/amd/pds_core/debugfs.c

## Purpose
`debugfs.c` exposes read-only diagnostic state for the `pds_core` driver. It creates a driver-level debugfs directory, per-device directories, device identity/VIF-type files, and per-QCQ queue/completion/interrupt inspection nodes.

## Important APIs/Data Structures
Public functions are `pdsc_debugfs_create()`, `pdsc_debugfs_destroy()`, `pdsc_debugfs_add_dev()`, `pdsc_debugfs_del_dev()`, `pdsc_debugfs_add_ident()`, `pdsc_debugfs_add_viftype()`, `pdsc_debugfs_add_qcq()`, and `pdsc_debugfs_del_qcq()`. The file uses `struct pdsc`, `struct pdsc_qcq`, `struct pdsc_queue`, `struct pdsc_cq`, `struct pdsc_intr_info`, `struct pds_core_dev_identity`, `seq_file`, `DEFINE_SHOW_ATTRIBUTE`, and `struct debugfs_regset32`.

## Control Flow
Module initialization calls `pdsc_debugfs_create()` to create the root directory. Probe calls `pdsc_debugfs_add_dev()` to create a PCI-named directory and a `state` file. Device initialization calls `pdsc_debugfs_add_ident()` after identify data is available; it avoids duplicating the `identity` file during reset/recovery by looking it up first. VIF initialization adds `viftypes`.

Queue allocation calls `pdsc_debugfs_add_qcq()`, which creates a QCQ directory containing DMA base/size counters, nested `q` and `cq` directories, and, for interrupt-backed queues, an `intr` directory with vector/index and a register set for interrupt control registers. Queue free and device remove call recursive removal helpers.

## Dependencies
The file depends on `core.h`, PCI naming, debugfs, seq_file show helpers, and PDS interrupt register layout. It reads live MMIO firmware heartbeat through `pdsc->info_regs`, so it assumes BARs are mapped when `identity` is read.

## Integration Points
`main.c` owns root create/destroy and per-device add/delete. `dev.c` adds identity after firmware identify. `core.c` adds queue entries on allocation and removes them on free. The exposed data helps correlate AdminQ/NotifyQ behavior from `adminq.c` and queue state from `core.c`.

## Risks
Debugfs is diagnostic and optional, but live MMIO reads can be invalid if files are read during teardown or after BAR unmap. The code mostly relies on recursive removal and lifecycle ordering rather than per-read locking. The interrupt regset allocation uses `devm_kzalloc()`, tying its lifetime to the device, while debugfs entries may be removed earlier.

## Test/Build Signals
Build signals are successful compilation with debugfs APIs available. Runtime signals include `/sys/kernel/debug/<driver>/<pci>/state`, `identity`, `viftypes`, `adminq0`, and `notifyq0` entries appearing after probe/setup, and disappearing cleanly on remove. Values should reflect ring sizes, descriptor pointers, interrupt vector assignment, and firmware heartbeat.
