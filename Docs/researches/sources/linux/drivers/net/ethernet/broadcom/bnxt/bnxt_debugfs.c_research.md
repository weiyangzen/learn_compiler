# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_debugfs.c

## Purpose
`bnxt_debugfs.c` implements debugfs visibility for selected bnxt runtime state. In this file the exposed state is receive DIM/coalescing algorithm state per RX-capable completion ring.

## Important APIs/Data Structures
Public lifecycle functions are `bnxt_debug_init()`, `bnxt_debug_exit()`, `bnxt_debug_dev_init()`, and `bnxt_debug_dev_exit()`.

The file owns a module-level `struct dentry *bnxt_debug_mnt`, which is the root debugfs directory `bnxt_en`. Each device gets a PCI-name directory under that root and a `dim` subdirectory containing one file per RX ring.

`debugfs_dim_read()` reads `struct dim` fields from `filep->private_data` and formats state, profile index, mode, tune state, step counters, and tired flag into a temporary string. `debugfs_dim_fops` wires simple open and read operations. `debugfs_dim_ring_init()` creates per-ring files.

## Control Flow
Module init calls `bnxt_debug_init()` to create the root directory. Device init calls `bnxt_debug_dev_init()`, which creates the per-PCI-device directory, creates its `dim` child, and iterates `bp->cp_nr_rings`. For each NAPI completion ring with an RX ring, it creates a debugfs file named by ring index and stores a pointer to that ring's `cpr->dim`.

Reads are single-shot: if `*ppos` is nonzero they return EOF. A null DIM pointer returns `-ENODEV`; allocation failure returns `-ENOMEM`; a user buffer smaller than the formatted output returns `-ENOSPC`; otherwise data is copied via `simple_read_from_buffer()`.

Device exit removes the entire per-device subtree and clears `bp->debugfs_pdev`. Module exit removes the root subtree.

## Dependencies
The file depends on kernel debugfs, module, PCI, DIM, and Broadcom HSI headers, plus `bnxt.h` for `struct bnxt`, NAPI, completion ring, and debugfs dentry fields.

## Integration Points
The debugfs entry points are called by driver/module lifecycle code. DIM state is shared with `bnxt_dim.c` and the RX completion rings in `struct bnxt_cp_ring_info`. Paths exposed to users are under `/sys/kernel/debug/bnxt_en/<pci-name>/dim/<ring-index>` when debugfs and `CONFIG_DEBUG_FS` are enabled.

## Risks
`debugfs_dim_ring_init()` uses a static `qname[12]` buffer for file names. `debugfs_create_file()` copies the name during creation in normal debugfs usage, but the static buffer would be unsafe if a future API retained the pointer.

The read path snapshots `struct dim` without explicit locking. Debug output may show transient or mixed state while DIM work updates fields, which is acceptable for diagnostics but not for synchronization.

`debugfs_create_dir()` return values are not checked. Later removal is recursive and tolerant, but failed creation can silently omit debug files.

## Test/Build Signals
Compile with `CONFIG_DEBUG_FS` should include this implementation; without it, `bnxt_debugfs.h` provides no-op inline functions. Runtime signals include creation/removal of the `bnxt_en` root, per-device PCI directory, `dim` directory, one readable file per RX ring, and stable teardown on device removal.
