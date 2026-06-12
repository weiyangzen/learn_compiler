# Research: sources/linux/drivers/net/wireless/ti/wlcore/debugfs.h

## Purpose
`debugfs.h` declares wlcore debugfs lifecycle helpers and macro templates for creating read-only and firmware-stat debugfs files. It gives chip-specific code a shared way to format small debugfs reads and register stats files.

## Important APIs and Data Structures
- `wl1271_format_buffer()` is declared with printf checking for safe formatted debugfs reads.
- Lifecycle declarations are `wl1271_debugfs_init()`, `wl1271_debugfs_exit()`, `wl1271_debugfs_reset()`, and `wl1271_debugfs_update_stats()`.
- `DEBUGFS_FORMAT_BUFFER_SIZE` fixes the local formatting buffer size at 256 bytes.
- `DEBUGFS_READONLY_FILE()` creates a read handler and `file_operations` for simple scalar values.
- `DEBUGFS_ADD()` and `DEBUGFS_ADD_PREFIX()` create read-only debugfs files with `0400` permissions.
- `DEBUGFS_FWSTATS_FILE()` and `DEBUGFS_FWSTATS_FILE_ARRAY()` generate firmware-stat readers that refresh stats before formatting a scalar or array.
- `DEBUGFS_FWSTATS_ADD()` registers a generated stats file under the `stats` dentry.

## Control Flow
The generated read functions take `file->private_data` as `struct wl1271 *`, optionally call `wl1271_debugfs_update_stats()`, read the requested field from `wl->stats.fw_stats`, and return formatted content through `wl1271_format_buffer()`. The generated `file_operations` use `simple_open` and generic llseek helpers.

## Dependencies
The header includes `wlcore.h` and relies on debugfs/VFS types, `simple_open`, `generic_file_llseek`, and firmware stats structs supplied by including translation units.

## Integration Points
`debugfs.c` uses the scalar file macros directly. Chip-specific wlcore variants can use the firmware-stat macros through `wlcore_debugfs_init()` to expose variant-specific stats without duplicating boilerplate.

## Risks
The macros assume `file->private_data` is a valid `struct wl1271 *` and that `wl->stats.fw_stats` points to the expected `struct_type`. Array readers append into a fixed 256-byte buffer, so long arrays may truncate. Macro expansion hides generated symbol names, making naming collisions possible if reused carelessly.

## Test and Build Signals
Compile-time coverage comes from all macro expansions in common and chip-specific debugfs code. Runtime validation is visible through readable generated files, refreshed firmware stats before reads, and absence of NULL stats dereferences after debugfs reset/exit.
