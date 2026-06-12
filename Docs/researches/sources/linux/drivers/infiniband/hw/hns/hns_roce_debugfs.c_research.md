# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_debugfs.c

## Purpose
This file creates debugfs entries for HNS RoCE software diagnostic counters. It exposes per-device DFX statistics under a module-level `hns_roce` debugfs root.

## Important APIs/Data Structures
- Static `hns_roce_dbgfs_root` stores the module root dentry.
- `hns_debugfs_seqfile_open()` opens generic `hns_debugfs_seqfile` readers with `single_open()`.
- `sw_stat_info[]` maps `enum hns_roce_sw_dfx_stat_index` values to debugfs display names.
- `sw_stat_debugfs_show()` prints each software counter from `hr_dev->dfx_cnt`.
- Public lifecycle functions are `hns_roce_init_debugfs()`, `hns_roce_cleanup_debugfs()`, `hns_roce_register_debugfs()`, and `hns_roce_unregister_debugfs()`.

## Control Flow
Module initialization creates `/sys/kernel/debug/hns_roce`. Device registration creates a per-PCI-device directory and a `sw_stat/sw_stat` read-only file. Opening the file passes the stored sequence descriptor to `single_open()`, and the show function iterates all software DFX counters. Device and module teardown remove their debugfs directories recursively.

## Dependencies
The file depends on Linux debugfs, seq_file, PCI naming, device APIs, and `hns_roce_device.h` for `struct hns_roce_dev`, debugfs container fields, and DFX counter indexes.

## Integration Points
The debugfs lifecycle should be called from HNS RoCE module/device init and exit. Counters are incremented by other driver paths such as command, AH, and CQ error handling.

## Risks
`sw_stat_info[]` must stay aligned with `HNS_ROCE_DFX_CNT_TOTAL`; missing names would print null strings. Debugfs creation errors are not checked, which is common for debugfs but means missing entries are tolerated silently. Readers observe atomic counter values without taking broader device locks.

## Test/Build Signals
Build signals include debugfs and seq_file API compatibility. Runtime signals include creation/removal of the expected debugfs tree, readable counter output, and counter changes when command/AH/CQ error paths are exercised.
