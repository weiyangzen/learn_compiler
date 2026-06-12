# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3_debugfs.c

## Purpose
`hns3_debugfs.c` builds and tears down the HNS3 debugfs hierarchy and implements several netdev-local debug readers. It creates per-device debugfs directories, maps debug command IDs to files, delegates hardware-specific readers to AE ops, and directly dumps queue, descriptor, page-pool, coalescing, capability, and device-spec information.

## Important APIs/data structures
- Global `hns3_dbgfs_root` stores the top-level debugfs dentry registered by `hns3_dbg_register_debugfs()`.
- `hns3_dbg_dentry[]` defines child directories such as `tm`, `tx_bd_info`, `rx_bd_info`, `mac_list`, `reg`, `queue`, `fd`, and `common`.
- `hns3_dbg_cmd[]` maps debugfs file names to `enum hnae3_dbg_cmd`, target dentry, and initializer function.
- `hns3_dbg_cap[]` maps human-readable capability names to `HNAE3_DEV_CAP_BITS`.
- `hns3_dbg_data` objects carry handle, command, and queue ID for per-queue BD files.
- Public lifecycle functions are `hns3_dbg_init()`, `hns3_dbg_uninit()`, `hns3_dbg_register_debugfs()`, and `hns3_dbg_unregister_debugfs()`.

## Control flow
Module-level debugfs setup calls `hns3_dbg_register_debugfs()` to create the root directory. Per-device setup in `hns3_dbg_init()` creates a PCI-name directory under that root, stores it in `handle->hnae3_dbgfs`, creates all non-common child directories, then iterates `hns3_dbg_cmd[]`. It skips TM nodes on V2-or-older devices and PTP info when PTP capability is absent. Each command must have an initializer; failures remove the per-device tree and return an error.

There are three initializer styles. `hns3_dbg_bd_file_init()` allocates per-queue `hns3_dbg_data` and creates one read-only file per available channel. `hns3_dbg_common_init_t1()` selects local reader functions for queue, page-pool, coalescing, and device-info files and creates seq files. `hns3_dbg_common_init_t2()` asks AE ops `dbg_get_read_func()` for hardware-specific readers and creates seq files from returned functions.

Reader functions use `seq_file` output. Queue readers validate ring state, reject reset/inactive conditions during iteration, and read MMIO ring registers. BD readers dump descriptor fields from software rings. Device info prints capability bits and device specs. Coalescing output combines software DIM/coalesce state with hardware GL/QL registers. Page-pool output reports per-RX-ring pool counters and parameters.

## Dependencies
The file depends on Linux debugfs, device, seq_file, and string choice helpers. It includes `hnae3.h`, `hns3_debugfs.h`, and `hns3_enet.h`. It uses many HNS3 netdev structures, ring register offsets, descriptor layouts, NIC state bits, vector/coalescing structures, page-pool fields, and helper functions such as `hns3_get_ae_dev()`, `hns3_get_ops()`, `hns3_get_max_available_channels()`, and `hns3_get_handle()` indirectly through seq file private data helpers.

## Integration points
- `hnae3.h` supplies debug command IDs, capability bits, seq-file-to-handle helpers, and AE debug callback type.
- `hns3_debugfs.h` supplies debugfs metadata structures used by this implementation.
- AE implementations provide command-specific readers through `ops->dbg_get_read_func()` for type-2 commands.
- Netdev private state and ring structures from `hns3_enet.h` are read directly by local debugfs readers.
- Debugfs lifecycle should be tied to driver/module probe and remove so root and per-device entries are cleaned up.

## Risks
- `hns3_dbg_dentry[]` is global but stores per-device child dentries; concurrent multi-device initialization could overwrite entries and misplace files if not externally serialized or if assumptions about initialization order change.
- Queue and page-pool readers access live ring state and MMIO; they guard reset state during loops, but races remain if teardown frees rings after checks.
- BD dump files expose all descriptors in a queue and assume `data->qid` remains within `kinfo.num_tqps`.
- `hns3_dbg_common_init_t2()` returns errors from AE debug reader lookup, so adding a command without AE support can make the whole debugfs init fail.
- File names for per-queue BD entries are bounded by `HNS3_DBG_FILE_NAME_LEN`; very large queue indices should be considered when changing naming.

## Test/build signals
- Build signals include successful compilation against debugfs APIs, DIM state names, ring/descriptor structs, and capability enums.
- Runtime signals include creation of `/sys/kernel/debug/<root>/<pci-name>/...` entries, readable queue and common files, and clean removal without stale dentries.
- Useful validation includes reading queue info during normal traffic, during reset attempts, reading BD files for valid and invalid queue IDs, and checking PTP/TM command gating by capability/device version.
