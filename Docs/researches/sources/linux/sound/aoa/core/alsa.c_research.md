# Research: sources/linux/sound/aoa/core/alsa.c

## Purpose
Provides shared ALSA card and control/device helper functions for Apple Onboard Audio.

## Important APIs/Data Structures
`aoa_alsa_init()`, `aoa_get_card()`, `aoa_alsa_cleanup()`, `aoa_snd_device_new()`, and `aoa_snd_ctl_add()` manage the singleton AOA ALSA card and exported helper operations.

## Control Flow
Fabric registration calls `aoa_alsa_init()` to allocate/register an ALSA card. Codecs then add ALSA devices and controls through helpers. Cleanup frees the card and clears the global pointer.

## Dependencies
Depends on ALSA core APIs, module parameters, and AOA public structures.

## Integration Points
Called by `aoa_fabric_register()`/`aoa_fabric_unregister()` and codec init routines for Onyx/TAS/Toonie.

## Risks
Only one AOA card is supported; duplicate init returns busy. Helpers fail if called before a fabric initializes the card, so fabric-codec attach ordering matters.

## Test/Build Signals
Runtime signals include ALSA card creation with AppleOnbdAudio driver name, mixer/control registration, and cleanup on fabric/module removal.
