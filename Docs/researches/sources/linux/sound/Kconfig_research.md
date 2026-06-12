# Research: sources/linux/sound/Kconfig

## Purpose
Defines the top-level Linux sound configuration menu, ALSA/OSS entry points, and shared AC97 bus option.

## Important APIs/Data Structures
Major symbols are `SOUND`, `SOUND_OSS_CORE`, `SOUND_OSS_CORE_PRECLAIM`, `SND`, and `AC97_BUS`; the file also sources subsystem Kconfig files, including AC97 and AOA.

## Control Flow
If `SOUND` is enabled, OSS and ALSA menus become visible. If `SND` is enabled, ALSA core and per-bus/per-architecture driver Kconfigs are sourced. `AC97_BUS` is a standalone tristate outside the `SOUND` block so non-sound function drivers can select it.

## Dependencies
`SOUND` depends on `HAS_IOMEM || INDIRECT_IOMEM`. Child Kconfigs define their own dependencies.

## Integration Points
Drives `sound/Makefile` object inclusion and organizes configuration for `sound/ac97`, `sound/aoa`, and many other sound subtrees.

## Risks
Source ordering matters for subsystems that depend on earlier bus symbols such as USB or PCMCIA. `AC97_BUS` outside `SOUND` avoids hard dependencies but can surprise sound-only assumptions.

## Test/Build Signals
Menuconfig visibility and generated `.config` symbols are the main signals; build inclusion follows in `sound/Makefile`.
