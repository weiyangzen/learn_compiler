# Research: sources/linux/sound/aoa/Kconfig

## Purpose
Defines the Apple Onboard Audio top-level configuration and sources its fabric, codec, and soundbus submenus.

## Important APIs/Data Structures
`SND_AOA` is a tristate menu option dependent on `PPC_PMAC` and selecting `SND_PCM`.

## Control Flow
When `SND_AOA` is enabled, the fabric, codec, and soundbus Kconfig files become active.

## Dependencies
Depends on PowerMac PPC platform support and ALSA PCM.

## Integration Points
Feeds `sound/aoa/Makefile` and organizes the AOA core, layout fabric, codecs, and soundbus pieces.

## Risks
Platform dependency restricts visibility; enabling only pieces without the matching fabric/codec stack can produce no usable audio device.

## Test/Build Signals
Config signal is `CONFIG_SND_AOA`; build signal is traversal into `sound/aoa/`.
