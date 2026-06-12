# Research: sources/linux/sound/sound_core.c

## Purpose

`sound_core.c` provides the common Linux sound device class and, when `CONFIG_SOUND_OSS_CORE` is enabled, legacy OSS soundcore registration and open dispatch. The common part creates the `sound` class and `/dev/snd/*` devnode policy for non-OSS-major devices; the optional OSS part manages legacy `SOUND_MAJOR` minors and module autoload compatibility.

## Important APIs/Data Structures

- `sound_class` is exported for ALSA and other sound devices; `sound_devnode()` maps non-`SOUND_MAJOR` devices to `snd/<devname>`.
- `init_soundcore()` initializes optional OSS soundcore and registers the class.
- Under `CONFIG_SOUND_OSS_CORE`, `struct sound_unit` stores a legacy minor, fops pointer, list link, and device name.
- `chains[SOUND_STEP]` holds ordered minor chains by low nibble.
- Exported OSS APIs include `register_sound_special_device()`, `register_sound_special()`, `register_sound_mixer()`, `register_sound_dsp()`, and matching unregister functions.
- `soundcore_fops.open` dispatches opens from the generic legacy char device to registered subdriver fops.

## Control Flow

At subsystem init, the file initializes OSS support if configured, then registers `sound_class`. Cleanup unregisters OSS state and the class.

In OSS mode, registration allocates a `sound_unit`, finds a free or requested minor under `sound_loader_lock`, optionally registers a one-minor char device when not preclaiming the whole major, and creates a class device. Unregistration removes the unit from the chain, unregisters the char device when needed, destroys the device node, and frees memory.

Opening a legacy OSS device computes its chain/minor, maps `audio` and `dspW` aliases back to the `dsp` chain, looks up registered fops, optionally requests legacy and standard module aliases when preclaiming, replaces the file operations, and delegates to the subdriver's open callback.

## Dependencies

The common part depends on Linux device class, module, major/minor, and ALSA core headers. The OSS part depends on `CONFIG_SOUND_OSS_CORE`, char-device registration, spinlocks, module autoloading, legacy `<linux/sound.h>`, and the `SOUND_MAJOR` allocation.

## Integration Points

ALSA core code uses the exported `sound_class`. Legacy OSS or OSS-emulation drivers use the exported registration helpers to claim mixer, DSP, MIDI, sequencer, and special minors. The `soundcore.preclaim_oss` module parameter and `CONFIG_SOUND_OSS_CORE_PRECLAIM` control whether the whole major is claimed or only active minors are registered.

## Risks

The optional OSS preclaim behavior intentionally traps all `SOUND_MAJOR` opens and is marked for eventual removal. Minor allocation uses linked lists and low-nibble chains; wrong unit values can collide or map to unknown names. `soundcore_open()` depends on module/fops lifetime assumptions after `replace_fops()`. Device creation return values are not checked in `sound_insert_unit()`.

## Test/Build Signals

Build signals include `sound_class` export and optional OSS exports only under `CONFIG_SOUND_OSS_CORE`. Runtime validation includes class registration at `subsys_initcall`, `/dev/snd/*` devnode naming for ALSA devices, successful registration/unregistration of OSS minors, module autoload requests for missing preclaimed OSS devices, and correct dispatch to subdriver fops.
