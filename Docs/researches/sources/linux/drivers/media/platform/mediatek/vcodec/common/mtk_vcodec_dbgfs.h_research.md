# Research: sources/linux/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_dbgfs.h

## Purpose
Declares the debugfs data model and debugfs lifecycle APIs for MediaTek vcodec. It also provides no-op inline replacements when debugfs is disabled.

## Important APIs/Data Structures
`enum mtk_vdec_dbgfs_log_index` selects picture-info and format output. `struct mtk_vcodec_dbgfs_inst` records one decoder context on a list. `struct mtk_vcodec_dbgfs` owns the root dentry, list, lock, command buffer, buffer size, and instance count. Public APIs mirror create/remove/init/deinit.

## Control Flow
When `CONFIG_DEBUG_FS` is enabled, callers use real exported functions. Otherwise, the same calls compile away, allowing decoder and encoder paths to call debugfs hooks unconditionally.

## Dependencies
Forward-declares decoder device/context types and relies on list, dentry, mutex, and bool definitions available through including C files and kernel headers.

## Integration Points
`struct mtk_vcodec_dec_dev` embeds `struct mtk_vcodec_dbgfs`. Decoder open/release and probe/remove call these APIs; debugfs implementation dereferences decoder contexts to report formats and picture sizes.

## Risks
The header intentionally hides implementation when debugfs is off, so tests that depend on debug files must account for config. Since the debugfs instance stores raw context pointers, removal must happen before context memory is freed.

## Test/Build Signals
Build signals are either real function references resolved from `mtk_vcodec_dbgfs.o` or no-op inline compilation. Runtime signal is debugfs root creation only when `CONFIG_DEBUG_FS` is enabled.
