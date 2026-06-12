# Research: sources/linux/drivers/staging/greybus/audio_apbridgea.h

## Purpose
`audio_apbridgea.h` defines the APBridgeA-specific audio control protocol used to configure I2S communication between the MSM8994 DSP and APBridgeA.

## Important APIs/data structures
- Defines operation type constants from `AUDIO_APBRIDGEA_TYPE_SET_CONFIG` through TX/RX shutdown operations.
- Defines PCM format and rate bitmasks plus TX/RX direction flags.
- Defines packed request structures headed by `struct audio_apbridgea_hdr` with type and I2S port.

## Control flow
The header does not execute logic; `audio_apbridgea.c` instantiates these packed structures and sends them over Greybus host-device control messages. Consumers select request types and fill little-endian fields according to these definitions.

## Dependencies
Depends on kernel integer types and `BIT()` from included kernel context. The protocol comments bake in hardware assumptions: stereo, Philips/NXP I2S, DSP as clock master, and fixed clock/data edge behavior.

## Integration points
This header is included by APBridgeA helper implementation and codec paths that need direction, rate, and format constants. It is part of the APBridgeA protocol contract rather than the generic Greybus audio protocol.

## Risks
The protocol is hardware-specific and assumes fixed I2S behavior. Rate/format masks allow many values, but the current codec path only validates and uses 48 kHz, 16-bit stereo. Packed structures must remain ABI-compatible with firmware.

## Test/build signals
Build success of `audio_apbridgea.c` and `audio_codec.c` validates struct and constant usage. Runtime validation depends on APBridgeA firmware accepting the serialized request types.
