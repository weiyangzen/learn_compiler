# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3_debugfs.h

## Purpose
`hns3_debugfs.h` declares the small metadata types used by HNS3 debugfs setup. It defines debug item formatting metadata, per-file private data, debugfs dentry categories, command registration metadata, and capability-name mapping metadata.

## Important APIs/data structures
- `HNS3_DBG_ITEM_NAME_LEN` and `HNS3_DBG_FILE_NAME_LEN` bound debug item and generated file names.
- `struct hns3_dbg_item` stores an item name and spacing interval for tabular output helpers.
- `struct hns3_dbg_data` is the private data for per-queue descriptor debugfs files; it carries the `hnae3_handle`, debug command, and queue ID.
- `enum hns3_dbg_dentry_type` enumerates debugfs subdirectories used by `hns3_debugfs.c`.
- `struct hns3_dbg_dentry_info` stores a directory name and its created dentry.
- `struct hns3_dbg_cmd_info` maps a debugfs file name to an HNAE3 debug command, directory, and initializer callback.
- `struct hns3_dbg_cap_info` maps capability display names to `enum HNAE3_DEV_CAP_BITS`.

## Control flow
This header has no executable flow. `hns3_debugfs.c` instantiates arrays of these structures, then `hns3_dbg_init()` iterates command metadata to create directories/files and stores `hns3_dbg_data` in file private data for queue-specific readers.

## Dependencies
The header includes `hnae3.h` for `struct hnae3_handle`, `enum hnae3_dbg_cmd`, and `enum HNAE3_DEV_CAP_BITS`. It also relies on debugfs dentry types through forward declarations supplied by included kernel headers in implementation units.

## Integration points
- `hns3_debugfs.c` is the primary consumer and defines the command/dentry/capability arrays using these types.
- AE debug reader dispatch uses the `enum hnae3_dbg_cmd` carried in `struct hns3_dbg_cmd_info` and `struct hns3_dbg_data`.
- Per-queue BD debugfs files receive `struct hns3_dbg_data` instances as private data.

## Risks
- Name length constants must remain large enough for generated debugfs file names, especially queue-indexed BD files.
- Adding a new dentry enum requires updating the implementation array in the same order.
- `struct hns3_dbg_cmd_info.init` is mandatory for commands created by `hns3_dbg_init()`; NULL entries cause debugfs initialization failure.

## Test/build signals
- Build signals include successful compilation of debugfs metadata arrays and reader initializers.
- Runtime validation is through debugfs tree creation, correct placement of command files under their dentry categories, and successful per-queue file private-data access.
