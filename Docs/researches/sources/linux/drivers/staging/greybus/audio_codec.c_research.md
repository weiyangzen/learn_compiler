# Research: sources/linux/drivers/staging/greybus/audio_codec.c

## Purpose
`audio_codec.c` implements the APBridge ALSA SoC dummy codec. It bridges ALSA DAI/DAPM operations to Greybus audio management and APBridgeA protocol calls, dynamically registers module topology into the SoC card, and manages jack reporting for Greybus audio modules.

## Important APIs/data structures
- Maintains global `gbcodec` pointing to `struct gbaudio_codec_info`.
- Uses `struct gbaudio_module_info`, `struct gbaudio_data_connection`, `struct gbaudio_codec_dai`, and `struct gbaudio_stream_params` from `audio_codec.h`.
- Exports `gbaudio_module_update()`, `gbaudio_register_module()`, and `gbaudio_unregister_module()`.
- Defines `gbcodec_dai_ops` for startup, shutdown, hw_params, prepare, and mute/unmute stream operations.

## Control flow
Platform probe registers one SoC component and one DAI named `apb-i2s0`. Codec component probe initializes module and DAI tracking lists. ALSA startup marks stream state and prevents suspend; `hw_params` validates 48 kHz, 16-bit stereo and configures APBridgeA; `prepare` sets APBridgeA data size; `mute_stream` maps unmute/mute to prepare/start or stop/shutdown commands. DAPM widget events call `gbaudio_module_update()`, which registers CPorts, sends Greybus PCM/data-size/activate commands, and unregisters/deactivates on disable. Module registration adds parsed topology controls/widgets/routes and jack devices to the live SoC card.

## Dependencies
Depends on ALSA SoC component, DAI, DAPM, jack, PCM params, PM wakeup, input key codes, Greybus audio protocol helpers, APBridgeA helpers, audio manager descriptors, and helper cleanup functions.

## Integration points
`audio_module.c` calls `gbaudio_register_module()` after probing a Greybus audio bundle and calls `gbaudio_unregister_module()` on disconnect. `audio_topology.c` creates controls/widgets/routes consumed here. Userspace sees ALSA controls, DAPM paths, PCM DAI capabilities, and jack events.

## Risks
`gbcodec` is a single global codec instance, so multi-codec scenarios are not represented. The codec rejects anything except 48 kHz, S16_LE, two channels despite DAI channels allowing one to two channels. Many paths assume I2S port 0 and fixed data size 192. Module cleanup only issues stop/shutdown if the module list is singular, which makes multi-module stream teardown subtle.

## Test/build signals
Build signals are `gb-audio-codec.o` linking with helper and APBridgeA symbols. Runtime signals include platform match `"toshiba,apb-dummy-codec"`, ALSA DAI registration, dynamically added controls/widgets/routes, jack reports, and absence of Greybus command errors during playback/capture.
