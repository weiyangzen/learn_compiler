# Research: sources/linux/sound/ac97/bus.c

## Purpose
Implements the newer AC97 Linux driver-model bus with controller registration, codec scanning, device binding, sysfs reset controls, runtime PM, and codec driver registration.

## Important APIs/Data Structures
Exports `snd_ac97_codec_driver_register()`, `snd_ac97_codec_driver_unregister()`, `snd_ac97_codec_get_platdata()`, `snd_ac97_controller_register()`, and `snd_ac97_controller_unregister()`. Core structures are `ac97_controller`, `ac97_codec_device`, `ac97_codec_driver`, `ac97_controller_ops`, and `ac97_bus_type`.

## Control Flow
Controller registration allocates an adapter id/device, resets the bus, scans available codec slots by reading vendor ID registers, and creates codec devices. The bus match/probe path compares vendor IDs, enables the AC97 clock and runtime PM, then calls the codec driver's probe. Removal reverses probe state and controller unregister tears down codecs and adapter devices.

## Dependencies
Uses Linux driver core, IDR, mutexes, device tree child matching, clocks, runtime PM, sysfs attributes, AC97 register definitions, and local `ac97_core.h` ID matching.

## Integration Points
Built by `sound/ac97/Makefile` for `CONFIG_AC97_BUS_NEW`. Controller drivers call the exported controller API; codec drivers register on `ac97_bus_type`; optional compat code wraps this for legacy ALSA AC97 users.

## Risks
Controller and codec lifetime is subtle: unregistered codecs are moved to an unbound controller before device unregister. Runtime PM/clock enable order must be balanced on probe failure and remove. Sysfs reset operations run under the global controller mutex.

## Test/Build Signals
Build signals include `CONFIG_AC97_BUS_NEW`. Runtime signals include `ac97bus` registration, `ac97-N` adapter devices, codec `vendor_id` sysfs files, successful codec-driver probe, and reset sysfs operations.
