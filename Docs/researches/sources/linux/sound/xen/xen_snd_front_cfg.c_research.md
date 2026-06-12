# Research: sources/linux/sound/xen/xen_snd_front_cfg.c

## Purpose
This file parses XenStore configuration for the Xen sound frontend and converts it into ALSA PCM topology and hardware constraints.

## Important APIs/Data Structures
`CFG_HW_SUPPORTED_RATES` and `CFG_HW_SUPPORTED_FORMATS` map XenStore string values to ALSA rate and format masks. `SND_DRV_PCM_HW_DEFAULT` supplies fallback constraints. The exported API is `xen_snd_front_cfg_card`, which fills `front_info->cfg` and returns total stream count.

## Control Flow
`xen_snd_front_cfg_card` counts device nodes under the frontend XenBus path, reads card-level default hardware constraints, allocates PCM instance config, and calls `cfg_device` for each device. `cfg_device` reads a device name, inherits and overrides PCM hardware limits, counts stream nodes up to `VSND_MAX_STREAM`, allocates playback/capture stream arrays, and calls `cfg_stream`. `cfg_stream` reads the stream type, assigns a global stream index, stores the XenStore path, and reads stream-specific hardware overrides. Constraint parsing uses comma-separated lists for sample rates/formats and numeric fields for channels and buffer size.

## Dependencies
It depends on XenBus reads/existence checks, Xen sound protocol field names and string constants, ALSA `snd_pcm_hardware`, and device-managed allocation through the frontend device.

## Integration Points
`xen_snd_front.c` calls this during backend `InitWait` before event channels are created. `xen_snd_front_evtchnl.c` uses the resulting stream indexes and paths to allocate/publish channels. `xen_snd_front_alsa.c` uses the parsed instances and constraints to build ALSA PCMs.

## Risks
Malformed XenStore stream type or absent device nodes abort initialization. Unsupported rate/format strings are silently ignored, falling back to inherited constraints if no recognized value appears. Device path allocation mixes managed and unmanaged strings carefully; ownership mistakes would leak or double free.

## Test/Build Signals
Runtime signals include successful parsing of XenStore device/stream topology, correct playback/capture stream counts, valid ALSA constraints, and graceful `-ENODEV` when no devices are configured.
