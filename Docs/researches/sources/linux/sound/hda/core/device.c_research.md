# Research: sources/linux/sound/hda/core/device.c

## Purpose
This file implements HD-audio codec core device lifecycle, verb helpers, codec topology discovery, runtime power helpers, vendor naming, PCM format conversion/query helpers, connection-list parsing, and power-state synchronization.

## Important APIs/Data Structures
- `snd_hdac_device_init()`, `snd_hdac_device_exit()`, `snd_hdac_device_register()`, and `snd_hdac_device_unregister()` manage `struct hdac_device` lifecycle on `snd_hda_bus_type`.
- `snd_hdac_read()`, `snd_hdac_exec_verb()`, `_snd_hdac_read_parm()`, `snd_hdac_read_parm_uncached()`, and `snd_hdac_override_parm()` provide verb and parameter access.
- `snd_hdac_refresh_widgets()` discovers widget node ranges and initializes widget sysfs state.
- `snd_hdac_get_connections()` parses short/long connection-list encodings including ranges.
- Runtime PM helpers include `snd_hdac_power_up()`, `snd_hdac_power_down()`, `snd_hdac_power_up_pm()`, `snd_hdac_keep_power_up()`, and `snd_hdac_power_down_pm()`.
- `snd_hdac_stream_format_bits()`, `snd_hdac_stream_format()`, `snd_hdac_spdif_stream_format()`, `snd_hdac_query_supported_pcm()`, and `snd_hdac_is_supported_format()` translate/query PCM capabilities.

## Control Flow
Device initialization creates and names the device, attaches it to the HDA bus, initializes locks and runtime PM state, adds the codec to the bus, reads vendor/subsystem/revision parameters, locates AFG/MFG nodes, refreshes widgets, reads power capabilities, fixes subsystem ID when needed, assigns vendor/chip names, and returns a ready core device. Registration adds the device to the model and initializes widget sysfs under `widget_lock`. Verb helpers encode address/NID/verb/parameter fields, call a codec override if present, otherwise execute through the bus. PCM queries read node or AFG parameters, translate HDA bit fields into ALSA rate/format/subformat/bps outputs, and validate requested formats.

## Dependencies
The file depends on the HDA bus type, HDA regmap helpers, widget sysfs helpers, runtime PM, ALSA PCM parameter utilities, HDA register constants, and bus verb execution. It assumes controller code can send verbs before codec initialization completes.

## Integration Points
Controller codec-probing paths allocate and initialize `hdac_device` instances through these APIs. Codec drivers bind through `snd_hda_bus_type` and use the exported verb, power, topology, and PCM-format helpers. Sysfs integration enters through `hdac_dev_attr_groups` and `hda_widget_sysfs_*` calls.

## Risks
Initialization performs hardware reads before the codec is registered, so failures must call `put_device()` to trigger cleanup. Connection-list parsing handles malformed codecs but can return zero on repeated null entries or warnings on invalid ranges. Runtime PM helpers distinguish normal and PM-recursive paths; using the wrong helper can deadlock or imbalance power references. Format query errors propagate when codecs report no rates or no stream formats.

## Test/Build Signals
Runtime signals include successful codec vendor/chip naming, valid AFG/MFG discovery, widget sysfs creation, correct module alias strings, successful verb reads, valid connection lists, and correct PCM constraints for codec widgets. Build signals include exported symbols resolving for codec, regmap, sysfs, and controller users.
