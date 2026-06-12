# Research: sources/linux/sound/aoa/codecs/toonie.c

## Purpose
Implements the simple AOA Toonie codec driver used on Mac Mini hardware.

## Important APIs/Data Structures
Defines `struct toonie`, static `toonie_codec_info`, transfer descriptors, `toonie_init_codec()`, `toonie_exit_codec()`, and module init/exit registering an `aoa_codec`.

## Control Flow
Module init allocates/registers a codec. Fabric attach creates a minimal ALSA sound device and associates codec info with the soundbus device. Suspend/resume hooks are present but simple.

## Dependencies
Depends on AOA core helper APIs, ALSA device registration, and soundbus codec-info definitions.

## Integration Points
Built by `SND_AOA_TOONIE`; layout fabric can attach it to a soundbus device and use its transfer capabilities.

## Risks
Global singleton state means only one Toonie codec instance is expected. Minimal controls make fabric routing and soundbus setup responsible for most behavior.

## Test/Build Signals
Build signal is `snd-aoa-codec-toonie`. Runtime signals include module init, codec attach, ALSA device creation, and sound output on matching hardware.
