# Research: sources/linux/sound/pci/ice1712/maya44.c

## Purpose
This file implements board support for the ESI Maya44. It manages two WM8776 codecs over I2C, Maya-specific playback/capture controls, GPIO-controlled phantom power, mic relay and S/PDIF capture switching, card-specific routing, supported rates, and EEPROM override data.

## Important APIs/data structures
- `struct snd_wm8776` caches a codec I2C address, register image, per-control volume values, and switch bits.
- `struct snd_maya44` stores the parent `snd_ice1712`, two codec instances, and a mutex.
- `vol_info[]` describes headphone/crossmix, DAC, and ADC volume ranges, register pairs, masks, mute values, update bits, and ADC mux bits.
- `maya_controls[]` defines mixer controls for crossmix, PCM playback, line capture, playback/bypass switches, capture source, phantom power, S/PDIF capture, and hardware playback route.
- `dac_rates` restricts the board to the supported rate list.
- `snd_vt1724_maya44_cards[]` exports the board table.

## Control flow
`maya44_init()` allocates board state, initializes two WM8776 codecs at addresses `0x34` and `0x36`, selects line input, sets total DAC/ADC counts to four each, overrides hardware rate constraints, registers a rate-change hook, forces RDMA1 for ADC capture, and marks routing as board-owned. Control callbacks operate on cached codec state under `chip->mutex`, writing changed bits via `wm8776_write_bits()`. `set_rate()` updates WM8776 master-mode ratio fields after the common driver changes the VT1724 rate. `maya44_add_controls()` registers the board-specific mixer controls.

## Dependencies
The file depends on `ice1712.h` and `envy24ht.h` for chip and GPIO helpers, `snd_vt1724_write_i2c()` for codec writes, ALSA control/TLV helpers, and the route helpers `snd_ice1724_get_route_val()` and `snd_ice1724_put_route_val()` from `ice1724.c`.

## Integration points
The common driver calls `maya44_init()` through `chip_init` and `maya44_add_controls()` through `build_controls`. `ice->gpio.set_pro_rate` points at `set_rate()` so codec ratio state follows sample-rate changes. `ice->own_routing = 1` suppresses generic routing controls in favor of the Maya route mapping.

## Risks
WM8776 writes use local register caches; any out-of-band codec state changes would make ALSA controls stale. The code comments indicate uncertainty about playback route controls beyond four entries. GPIO bits include inverted semantics for phantom power and S/PDIF capture, so polarity mistakes can affect external hardware behavior. ADC rate handling caps the ADC ratio differently from DAC ratio and relies on the codec being in slave mode.

## Test/build signals
Build signals include successful use of WM8776 register constants and exported Maya card table linkage. Runtime signals include detection as `"ESI Maya44"`, four DAC and four ADC channels, working `H/W Playback Route`, selectable line/mic capture source, phantom power and S/PDIF capture controls, and stable playback/capture across the board's custom rate list.
