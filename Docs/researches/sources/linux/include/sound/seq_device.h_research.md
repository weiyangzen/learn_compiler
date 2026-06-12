# Research: sources/linux/include/sound/seq_device.h

## Purpose
This header defines ALSA sequencer device and driver registration interfaces. It lets sequencer-related kernel modules expose devices with driver-specific argument storage and bind them to sequencer driver probe/remove callbacks.

## Important APIs and Data Structures
`struct snd_seq_device` records the sound card, device number, driver ID, name, argument size, driver and caller private data, private cleanup callback, and embedded `struct device`. `struct snd_seq_driver` provides `probe()` and `remove()` callbacks, an embedded `struct device_driver`, an ID string, and expected argument size. APIs include `snd_seq_device_new()`, `__snd_seq_driver_register()`, `snd_seq_driver_unregister()`, and optional `snd_seq_device_load_drivers()`. Helper macros include `to_seq_dev()`, `to_seq_drv()`, `SNDRV_SEQ_DEVICE_ARGPTR()`, `snd_seq_driver_register()`, and `module_snd_seq_driver()`.

## Control Flow
A caller creates a sequencer device with `snd_seq_device_new()`, selecting a driver ID and extra argument area size. A sequencer driver registers its callback table and ID. The bus-style driver core then invokes `probe()` with the sequencer device, where the driver allocates or registers low-level resources and stores them in `driver_data`; `remove()` releases those resources.

## Dependencies
The header depends on ALSA card objects, Linux device/driver model embedding, module ownership, and module auto-loading when `CONFIG_MODULES` is enabled. Generic sequencer device IDs identify MIDI synth, OPL3 synth, and UMP client devices.

## Integration Points
It is the registration layer used by sequencer-backed ALSA devices that are discovered or created by sound-card drivers. It bridges generic ALSA device lifetime with sequencer-specific driver binding.

## Risks
The driver’s `argsize` must match the device’s allocated argument storage, and users of `SNDRV_SEQ_DEVICE_ARGPTR()` must not overrun it. Lifetime management is split between `driver_data`, `private_data`, and `private_free`, so mismatched ownership can leak or double-free resources. Driver IDs are string-based and must match exactly.

## Test and Build Signals
Build signals include sequencer device drivers compiling as built-in and module forms. Runtime signals include successful auto-loading, probe/remove callback execution, valid device names and IDs, and clean sound-card teardown without dangling sequencer device resources.
