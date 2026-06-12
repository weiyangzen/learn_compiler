# Research: sources/linux/sound/soc/codecs/fs-amp-lib.h

## Purpose
Defines the FourSemi amplifier firmware ABI, command encodings, helper macros, parsed-scene structures, and the public firmware-load entry point shared by FourSemi amplifier drivers.

## Important APIs/Data Structures
Macros include byte extraction helpers, table-name and scene-count limits, command opcodes `FS_CMD_DELAY`, `FS_CMD_BURST`, `FS_CMD_UPDATE`, and `FS_SOC_ENUM_EXT` for custom ALSA enum controls. `enum fs_index_type` identifies firmware table types. Packed structures describe on-disk firmware: register values/bit updates, command packages, table indexes, tables, scene indexes, register tables, file tables, firmware date, and firmware header. Runtime structures include `fs_i2s_srate`, `fs_pll_div`, `fs_amp_scene`, and `fs_amp_lib`. The public function is `fs_amp_load_firmware()`.

## Control Flow
No executable control flow is present. The packed structures determine how `fs-amp-lib.c` walks firmware buffers and how device drivers such as `fs210x.c` execute command packages and scene tables.

## Dependencies
Relies on Linux integer types, `struct device`, and ALSA control types/macros through users that include the appropriate kernel and sound headers before this header. It is included by both the library implementation and FS210x driver.

## Integration Points
Device drivers populate `struct fs_amp_lib` with `dev` and `devid`, call `fs_amp_load_firmware()`, then consume `scene`, `table`, and parsed register/effect/model pointers. `fs_pll_div` and `fs_i2s_srate` are also used by amplifier drivers for clock/sample-rate tables.

## Risks
The ABI uses packed, flexible-array structures mapped directly onto firmware bytes, so alignment, endian assumptions, and offset correctness are critical. `FS_CMD_BURST` is defined but not implemented by `fs210x_set_cmd_pkg()`, so firmware using it may fail with the current FS210x consumer. Delay commands are capped at 100 ms by macro.

## Test/Build Signals
Successful compilation of `fs-amp-lib.c` and `fs210x.c` validates structure and macro names. Runtime validation comes from firmware CRC/device matching, scene parsing, command execution, and correct ALSA control creation from parsed scene data.
