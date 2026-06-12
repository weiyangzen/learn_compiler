# Research: sources/linux/sound/soc/sof/ipc3-loader.c

## Purpose
This file implements IPC3 firmware validation, extended manifest parsing, and generic firmware module loading into DSP memory.

## Important APIs/data structures
The exported ops object is `ipc3_loader_ops` with `.validate`, `.parse_ext_manifest`, and `.load_fw_to_dsp`. Helpers parse extended manifest elements for firmware version, window descriptors, compiler info, debug ABI, config data, and platform config data. Firmware loading uses `struct snd_sof_fw_header`, `struct snd_sof_mod_hdr`, and `struct snd_sof_blk_hdr`.

## Control flow
Manifest parsing first checks whether the firmware begins with `SOF_EXT_MAN_MAGIC_NUMBER`, validates manifest version and element sizes, iterates element headers, and dispatches by element type. Version/window/compiler elements call IPC3 helpers shared with boot-ready parsing; config data can initialize memory usage debug support. Firmware validation checks payload offset, SOF signature, and file-size consistency. Loading selects a platform `load_module` callback if available, otherwise uses `sof_ipc3_parse_module_memcpy()`, then iterates modules and blocks, validates sizes/types/alignment, and writes IRAM/DRAM/SRAM blocks through `snd_sof_dsp_block_write()`.

## Dependencies
The file depends on Linux firmware blobs, SOF firmware header definitions, IPC3 private helpers, SOF debug memory helpers, platform extended manifest parsing, and DSP block write ops.

## Integration points
`ipc3_ops.fw_loader` references this ops table. The generic SOF loader calls these hooks during firmware request, manifest handling, validation, and transfer to DSP. Extended manifest data populates the same `sdev->fw_ready`, `info_window`, and `cc_version` fields used after firmware ready.

## Risks
The parser must prevent out-of-bounds reads from untrusted firmware; size and remaining checks are central. Module/block size arithmetic must avoid wraparound and reject truncated firmware. Unsupported block types are ignored only for reserved/ROM ranges; unexpected types fail loading. Platform custom loaders must preserve the same validation expectations.

## Test/build signals
Build signals include IPC3 loader ops linkage. Runtime signals include valid firmware signature and file size logs, extended manifest ABI/version logs, loaded modules without "not enough data" errors, populated mailbox windows, and successful DSP boot after firmware transfer.
