# Research: sources/linux/include/sound/minors.h

## Purpose
This header defines ALSA device minor-number layout, device-type identifiers, OSS emulation minor layout, and module alias helpers for sound-service autoloading.

## Important APIs/Data Structures
Macros map between minor, card, and device indices: `SNDRV_MINOR_CARD`, `SNDRV_MINOR_DEVICE`, and `SNDRV_MINOR`. Static minor assignments cover control, sequencer, timer, compress, hwdep, rawmidi, and PCM playback/capture unless dynamic minors are enabled. With `CONFIG_SND_DYNAMIC_MINORS`, an enum supplies logical device-type IDs. OSS emulation macros define 16 minors per card and named OSS devices. `MODULE_ALIAS_SNDRV_MINOR` creates sound-service aliases.

## Control Flow
ALSA core and device registration code use these constants to allocate or interpret device minors. In static-minor builds, device type and minor range are numerically coupled. In dynamic-minor builds, callers use logical device types while allocation is decoupled.

## Dependencies
The header has no includes. OSS constants are gated by `CONFIG_SND_OSSEMUL`; dynamic behavior is gated by `CONFIG_SND_DYNAMIC_MINORS`.

## Integration Points
Control, hwdep, rawmidi, PCM, timer, sequencer, compress, and OSS emulation device registration paths consume these definitions. Module autoloading relies on the alias macro for service types.

## Risks
Minor-number ABI compatibility matters for userspace device nodes and autoloading. Static and dynamic minor builds expose different assumptions, so drivers should not hardcode ranges outside these macros. OSS minor definitions only exist with emulation enabled.

## Test/Build Signals
Build signals are static and dynamic minor configurations plus optional OSS emulation. Runtime signals include correct `/dev/snd/*` node creation, module autoloading, and correct mapping from opened minor to card/device.
