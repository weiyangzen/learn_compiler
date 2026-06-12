# Research: sources/linux/sound/core/oss/mulaw.c

## Purpose
This file implements Mu-Law to linear PCM conversion for OSS PCM plugins. It supports both encoding linear PCM to `SNDRV_PCM_FORMAT_MU_LAW` and decoding Mu-Law back to a linear native format.

## Important APIs/Data Structures
Core codec helpers are `linear2ulaw()` and `ulaw2linear()`. `struct mulaw_priv` stores selected conversion function, endian flag, native/copy offsets, byte counts, and signedness flip. The public builder is `snd_pcm_plugin_build_mulaw()`.

## Control Flow
The builder validates equal rate/channel count, selects encode or decode based on which side is Mu-Law, verifies the opposite side is linear, allocates a plugin, initializes native conversion metadata, and sets `mulaw_transfer()`. Decode reads one Mu-Law byte, expands to signed 16-bit linear, then writes into the native format. Encode reads native samples into signed 16-bit form and compresses each to one Mu-Law byte. Disabled channels are silenced or marked disabled.

## Dependencies
It depends on ALSA PCM format helpers, PCM area silence, and OSS PCM plugin infrastructure.

## Integration Points
The OSS PCM plugin chain uses this when OSS applications request or provide Mu-Law samples while the hardware/plugin path is linear PCM.

## Risks
The Mu-Law algorithm clips high magnitudes and intentionally complements code words. Native-format offset logic must handle unsigned samples, endian differences, and physical widths such as 24-bit-in-32-bit formats. Conversion is per-sample and can be CPU-heavy for many channels or high rates.

## Test/Build Signals
Build requires OSS PCM plugin support. Runtime validation should cover both encode and decode, signed and unsigned native formats, endian variants, disabled channels, and known Mu-Law reference vectors.
