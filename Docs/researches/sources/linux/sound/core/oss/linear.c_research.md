# Research: sources/linux/sound/core/oss/linear.c

## Purpose
This file implements linear PCM format conversion for OSS PCM plugins. It converts between linear sample formats with the same rate and channel count, handling width, endian, and signedness differences.

## Important APIs/Data Structures
`struct linear_priv` stores conversion offsets, byte counts, endian-conversion flag, and signedness flip mask. The public builder is `snd_pcm_plugin_build_linear()`, and the transfer callback is `linear_transfer()`.

## Control Flow
The builder validates equal rate/channel count and linear source/destination formats, allocates a plugin, initializes conversion metadata with `init_data()`, and assigns `linear_transfer()`. Transfer clamps frames to destination capacity, validates byte alignment under debug builds, and calls `convert()`. Each sample is copied into a temporary `u32`, optionally byte-swapped, sign-flipped, and copied into destination width/offset.

## Dependencies
It depends on ALSA PCM format introspection helpers and OSS PCM plugin infrastructure.

## Integration Points
The OSS PCM plugin chain uses this when an application format and hardware/plugin format differ but both are linear PCM.

## Risks
Offset math is the core risk, especially packed versus physical widths such as 24-bit samples in 32-bit containers. Signedness conversion flips the most significant bit in destination byte order; endian metadata must be correct. The conversion assumes byte-aligned areas.

## Test/Build Signals
Build requires OSS PCM plugins. Runtime validation should cover signed/unsigned, endian swaps, 8/16/24/32-bit widths, disabled-channel silence, and frame clamping to destination capacity.
