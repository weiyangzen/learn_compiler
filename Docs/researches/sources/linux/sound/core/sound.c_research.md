# Research: sources/linux/sound/core/sound.c

## Purpose
`sound.c` is the ALSA core character-device registry and module initialization file. It registers the ALSA major device, handles dynamic or static minor allocation, performs device autoload, and exposes minor lookup/registration APIs.

## Important APIs/Data Structures
Exports include `snd_major`, `snd_ecards_limit`, `sound_debugfs_root`, `snd_request_card()`, `snd_lookup_minor_data()`, `snd_register_device()`, and `snd_unregister_device()`. Static state includes `snd_minors[]`, `sound_mutex`, module parameters `major` and `cards_limit`, and root file operations `snd_fops`.

## Control Flow
The global `snd_open()` receives opens on the ALSA major, looks up or autoloads the target minor, swaps in the registered device file operations, and calls the target open method. `snd_register_device()` allocates a minor record, finds a free minor according to static or dynamic policy, sets `device->devt`, calls `device_add()`, and stores the record. Unregister scans by `struct device *`, removes the record, calls `device_del()`, and frees metadata.

## Dependencies
The file depends on Linux char-device, device model, module loading, debugfs, and ALSA card/info/minor helpers. Proc device listing is compiled under `CONFIG_SND_PROC_FS`.

## Integration Points
ALSA control, timer, sequencer, hwdep, rawmidi, PCM, and compress devices register through this file. Card autoload uses `snd-card-X`; global sequencer/timer autoload uses `snd-seq` and `snd-timer`.

## Risks
Minor lookup increments the card device reference when private data is returned; callers must unref the card. `snd_open()` temporarily drops and reacquires `sound_mutex` during autoload, so the minor can change. Static minor calculations must reject out-of-range card/device combinations to avoid collisions.

## Test/Build Signals
Signals include successful registration of the ALSA major, device node creation via `device_add()`, autoload behavior for control/sequencer/timer minors, `/proc/asound/devices` output, and clean unregister at module exit.
