# Research: sources/linux/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_dbgfs.c

## Purpose
Implements optional debugfs support for MediaTek vcodec. It creates decoder/encoder debug roots, exposes debug level knobs, and for decoder instances provides a command/read interface for picture information and active formats.

## Important APIs/Data Structures
Public exported functions are `mtk_vcodec_dbgfs_create`, `mtk_vcodec_dbgfs_remove`, `mtk_vcodec_dbgfs_init`, and `mtk_vcodec_dbgfs_deinit`. Internal file operations are `mtk_vdec_dbgfs_write` and `mtk_vdec_dbgfs_read`, backed by `vdec_fops`.

## Control Flow
Init creates `vcodec-dec` or `vcodec-enc`. Decoder init initializes the instance list, debug buffer, and `vdec` file. On context open, `mtk_vcodec_dbgfs_create` appends an instance record; release removes it. Writes store a command string such as `-help`, `-picinfo`, or `-format`; reads allocate a temporary buffer, inspect requested flags, iterate decoder instances under the debugfs mutex, and copy formatted output to userspace.

## Dependencies
Uses Linux debugfs, list/mutex helpers, decoder and encoder private headers, and `mtk_vcodec_util.h` debug variables. It is only built when the common Makefile sees `CONFIG_DEBUG_FS`.

## Integration Points
Decoder probe calls `mtk_vcodec_dbgfs_init(dev, false)` and remove calls deinit. Decoder open/release registers and unregisters per-context debug records. The exposed debug level variables affect logging macros in common and decoder code.

## Risks
The read buffer size is a simple `200 * inst_count` estimate and can truncate if output grows. `list_for_each_entry` removal stops after the first ID match. The write path stores arbitrary user command bytes in a fixed 1024-byte buffer through `simple_write_to_buffer`.

## Test/Build Signals
Runtime signals include `/sys/kernel/debug/vcodec-dec` or `vcodec-enc`, writable debug level files, a decoder `vdec` debug file, and output for `-picinfo`/`-format` matching active contexts.
