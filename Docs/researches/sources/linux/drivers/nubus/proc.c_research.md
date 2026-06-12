# Research: sources/linux/drivers/nubus/proc.c

## Purpose
This file implements procfs views for NuBus devices and optional NuBus ROM resources. It creates summary files and, when enabled by `nubus_populate_procfs`, mirrors board resource directories under `/proc/bus/nubus`.

## Important APIs/data structures
The main private data type is `struct nubus_proc_pde_data`, which stores either a ROM resource pointer plus size or a small inline integer value. Public helper functions are `nubus_proc_add_board()`, `nubus_proc_add_rsrc_dir()`, `nubus_proc_add_rsrc_mem()`, `nubus_proc_add_rsrc()`, and `nubus_proc_init()`.

The proc file operations use `single_open()`, `seq_read()`, `seq_lseek()`, and `single_release()`. `proc_bus_nubus_dir` holds `/proc/bus/nubus`.

## Control flow
`nubus_proc_init()` creates `/proc/nubus`, `/proc/bus/nubus`, and `/proc/bus/nubus/devices`. `/proc/nubus` delegates to `nubus_proc_show()` from `bus.c`; `devices` iterates functional resources and prints slot, category, type, software/hardware driver IDs, and slot address.

During ROM parsing, `nubus.c` calls the add helpers. If procfs population is disabled or a parent proc directory is unavailable, they return without creating entries. Resource directories store the board bytelane mask as parent data. Resource files either stream ROM bytes through `nubus_seq_write_rsrc_mem()` or emit a three-byte integer value.

## Dependencies
The file depends on procfs, seq_file, NuBus structures and helpers, global `nubus_populate_procfs`, and exported `nubus_proc_show()` from the bus layer. It also relies on parent proc directory data to recover byte-lane masks.

## Integration points
`nubus_init()` calls `nubus_proc_init()` before scanning. Resource parsing calls these helpers to create per-slot and per-resource procfs nodes. User space reads `/proc/nubus`, `/proc/bus/nubus/devices`, and optional resource files.

## Risks
Per-resource private data allocated for proc entries is not explicitly freed in this file; lifecycle depends on procfs cleanup semantics and long-lived entries. `nubus_proc_rsrc_show()` returns `-EFBIG` if the resource is larger than the current seq buffer. Optional population is disabled by default because resource traversal may be expensive or unsuitable for procfs.

## Test/build signals
The file builds when `CONFIG_PROC_FS` adds `proc.o`. Runtime signals are presence of `/proc/nubus` and `/proc/bus/nubus/devices`. With `nubus.populate_procfs=1`, slot directories and resource files should appear under `/proc/bus/nubus/<slot>`.
