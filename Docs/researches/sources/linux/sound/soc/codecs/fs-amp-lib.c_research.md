# Research: sources/linux/sound/soc/codecs/fs-amp-lib.c

## Purpose
Implements the common firmware-loading and table-parsing library for FourSemi amplifier drivers. It verifies firmware integrity/device ID, indexes firmware tables, builds scene descriptors, and exposes the parsed result to device-specific drivers.

## Important APIs/Data Structures
The exported API is `fs_amp_load_firmware(struct fs_amp_lib *amp_lib, const char *name)`. Internal helpers operate on `struct fs_fwm_header`, `struct fs_fwm_table`, `struct fs_fwm_index`, `struct fs_scene_index`, `struct fs_amp_scene`, `struct fs_reg_table`, and `struct fs_file_table` from `fs-amp-lib.h`. `amp_lib->table[]` stores located table pointers by `enum fs_index_type`, and `amp_lib->scene` stores parsed scene entries.

## Control Flow
`fs_amp_load_firmware()` requests firmware, duplicates it into devm memory, stores the header pointer, verifies CRC and device ID, parses all top-level table indexes, parses scenes, then logs project/device/date metadata. Table parsing treats the first table after the header as an index table and maps each typed offset into `amp_lib->table[type]`. Scene parsing validates scene count, allocates `struct fs_amp_scene` entries, resolves scene names from the string table, and attaches optional register/model/effect table pointers.

## Dependencies
Depends on Linux firmware loading, `crc16`, device-managed allocation, module exports, and packed firmware ABI definitions from `fs-amp-lib.h`.

## Integration Points
`fs210x.c` uses this library to load `fs210x_fwm.bin` or a board-specified firmware and then applies parsed scenes to registers and DSP RAM. Other FourSemi drivers can reuse the same firmware layout by filling `amp_lib->dev` and `amp_lib->devid`.

## Risks
Offset checks ensure offsets are inside table payload ranges but do not deeply validate every nested object size before later consumers dereference table contents. CRC verification starts at `hdr->crc_size` field as defined by the firmware ABI; corrupted header size fields can affect verification behavior. Scene count is capped at 16, so larger firmware scene sets fail.

## Test/Build Signals
Build signals include exported GPL symbol resolution and inclusion by device drivers. Runtime signals are successful firmware request, CRC match, device ID match, parsed scene count between 1 and 16, and logged project/device/date metadata.
