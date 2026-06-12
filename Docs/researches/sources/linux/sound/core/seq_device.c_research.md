# Research: sources/linux/sound/core/seq_device.c

## Purpose
`seq_device.c` implements the ALSA sequencer device bus. It lets sound cards register sequencer-related devices and lets sequencer drivers bind to them by id.

## Important APIs/Data Structures
Public APIs include `snd_seq_autoload_init()`, `snd_seq_autoload_exit()`, `snd_seq_device_load_drivers()`, `snd_seq_device_new()`, `__snd_seq_driver_register()`, and `snd_seq_driver_unregister()`. Static bus callbacks implement match, probe, remove, device release, snd_device register/disconnect/free, proc listing, and optional module autoload work.

## Control Flow
`snd_seq_device_new()` allocates a `snd_seq_device`, stores card/device/id/argsize data, initializes its embedded device on the sequencer bus, and registers it as an ALSA card device. When the card device registers, `snd_seq_device_dev_register()` adds the bus device and queues driver autoload if enabled. Bus match compares sequencer device ids; probe/remove call the corresponding `snd_seq_driver` callbacks.

## Dependencies
The file depends on Linux driver core bus APIs, ALSA card device lifecycle, proc/info support, module autoloading, and sequencer driver definitions from `<sound/seq_device.h>`.

## Integration Points
`seq_midi.c` and `seq_ump_client.c` register sequencer drivers on this bus. Rawmidi or UMP device owners create sequencer devices so those drivers can probe and create sequencer clients/ports.

## Risks
Autoload is intentionally blocked during initialization and later flushed/cancelled; ordering mistakes can miss driver loads or race module teardown. Device release frees variable-sized argument storage together with the base object, so `argsize` users must respect the allocated layout. Disconnect removes bus devices before final free.

## Test/Build Signals
Signals include bus registration at subsystem init, `/proc/asound/seq/drivers` listing when procfs is enabled, successful driver binding by id, autoload requests for `snd-seq-*`, and clean unbind on card removal.
