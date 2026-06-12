# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_debugfs.c

## Purpose
`hinic_debugfs.c` implements debugfs exposure for selected HiNIC queue and function table state. It creates per-device debug directories and read-only files that report SQ, RQ, and hardware function configuration fields.

## Important APIs/data structures
Public functions include `hinic_sq_debug_add/rem()`, `hinic_rq_debug_add/rem()`, `hinic_func_table_debug_add/rem()`, per-category init/uninit helpers, and global debugfs root register/unregister helpers. The implementation uses `struct hinic_debug_priv` from `hinic_dev.h`, enum-specific field lists, `hinic_dbg_cmd_fops`, and helper readers for SQ/RQ/function-table values. Function table reads use `struct hinic_cmd_lt_rd` and `struct tag_sml_funcfg_tbl` from `hinic_debugfs.h`.

## Control flow
Read operations derive the selected field index from `filp->private_data`, recover `struct hinic_debug_priv`, dispatch by debug type, format the result as hex text, and copy it to userspace. Creation helpers allocate debug private state, create a directory, and create one read-only file per field. Queue add/remove paths attach debug entries to individual TX/RX queues. Function table debug creates a shared directory and reads firmware table content through `hinic_port_msg_cmd()` on demand.

## Dependencies
The file depends on Linux debugfs and device APIs, HiNIC netdev state from `hinic_dev.h`, queue structures from included driver headers, hardware work queue indices, and port management command support. It uses `debugfs_create_dir()`, `debugfs_create_file()`, `debugfs_remove_recursive()`, and `simple_read_from_buffer()`.

## Integration points
Driver initialization can call `hinic_dbg_register_debugfs()` for a global root, then per-device `hinic_dbg_init()` to add SQ, RQ, and function table debug trees. Queue setup and teardown integrate through the exported add/remove helpers.

## Risks
Debugfs lifetime must match queue and device lifetime because private debug entries retain pointers to queues and `hinic_dev`. Function table reads issue management commands from debugfs read context and can fail or block if firmware is unavailable. Missing cleanup can leave stale dentries; premature cleanup can expose dangling private data.

## Test/build signals
Build signals include successful compilation with debugfs APIs. Runtime signals include expected debugfs directories/files, readable hex values for queue indices and function table fields, no firmware command failures during function table reads, and clean removal during device teardown.
