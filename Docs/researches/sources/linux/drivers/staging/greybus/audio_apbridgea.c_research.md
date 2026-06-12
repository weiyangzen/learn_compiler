# Research: sources/linux/drivers/staging/greybus/audio_apbridgea.c

## Purpose
`audio_apbridgea.c` provides helper functions for the special APBridgeA Greybus audio control protocol. It formats APBridgeA USB/host-device audio control requests for I2S configuration, CPort registration, and TX/RX stream lifecycle operations.

## Important APIs/data structures
- Exports `gb_audio_apbridgea_set_config()`, `gb_audio_apbridgea_register_cport()`, `gb_audio_apbridgea_unregister_cport()`, TX data-size/prepare/start/stop/shutdown helpers, and RX data-size/prepare/start/stop/shutdown helpers.
- Uses packed request structures and type constants from `audio_apbridgea.h`.
- Uses `struct gb_connection` and `gb_hd_output()` with `GB_APB_REQUEST_AUDIO_CONTROL`.

## Control flow
Each helper fills a protocol request header with operation type and little-endian I2S port, appends operation-specific fields, then sends it synchronously through the Greybus host device output path. Registering a CPort takes a runtime PM reference before sending; unregistering sends the command and drops the autosuspend reference afterward.

## Dependencies
Depends on Greybus connection/host-device APIs, runtime PM helpers, endian conversion helpers, and APBridgeA protocol definitions. It is used by the dummy codec and module cleanup paths in the audio stack.

## Integration points
`audio_codec.c` calls these helpers during ALSA DAI `hw_params`, `prepare`, and `mute_stream`, and during DAPM module enable/disable. `audio_module.c` establishes the data connections whose CPort IDs are passed here.

## Risks
Most helpers assume a valid connection and do not check `gb_hd_output()` payload compatibility beyond struct sizes. Runtime PM handling is asymmetric by design around CPort registration; failed register operations keep the PM reference until an unregister path runs only if callers maintain state carefully.

## Test/build signals
Build signals are symbol references from `gb-audio-codec.o`. Runtime signals include successful APBridgeA control transfers and lack of ratelimited errors from codec stream setup/teardown.
