# Research: sources/linux/sound/synth/emux/emux_hwdep.c

## Purpose
Provides the ALSA hwdep interface for EMUX wavetable devices. It exposes ioctls for version reporting, loading soundfont or effect patches, resetting/removing samples, querying sample memory, and changing per-port miscellaneous modes.

## Important APIs/data structures
- `snd_emux_init_hwdep()` creates a `SNDRV_HWDEP_IFACE_EMUX_WAVETABLE` hwdep device with exclusive access and ioctl handlers.
- `snd_emux_hwdep_ioctl()` dispatches EMUX ioctls.
- `snd_emux_hwdep_load_patch()` loads GUS patches, standard soundfont patch ranges, or hardware-specific FX via `emu->ops.load_fx`.
- `snd_emux_hwdep_misc_mode()` copies `struct snd_emux_misc_mode` from userspace and updates one port or all ports.

## Control flow
- Registration creates hwdep, assigns ioctl and compat ioctl handlers, stores `emu` as private data, and registers the ALSA card.
- `LOAD_PATCH` copies the patch header, chooses the loader by key/type, and passes a temporary client ID for regular soundfonts.
- `MISC_MODE` validates and nospec-sanitizes mode and port indices before writing `portptrs[].ctrls[]`.
- Deletion frees the hwdep device if present.

## Dependencies
- ALSA hwdep/core, userspace copy helpers, nospec index hardening, soundfont loading, and utility memory.
- Internal EMUX state from `emux_voice.h`.

## Integration points
- Called from `snd_emux_register()` and `snd_emux_free()`.
- Userspace patch loaders communicate with this interface through `SNDRV_EMUX_IOCTL_*`.
- Hardware-specific effect loading is delegated to `emu->ops.load_fx`.

## Risks
- `snd_emux_init_hwdep()` calls `snd_card_register()` during EMUX registration; card registration order must be compatible with the parent hardware driver.
- Patch length fields come from userspace and are forwarded to loaders, so loader-side validation is critical.
- Misc mode updates do not lock `register_mutex`, unlike proc reads and port usage paths.

## Test/build signals
- Hwdep creation should expose an exclusive EMUX wavetable hwdep interface.
- Ioctl tests should cover version, memory availability with/without `emu->memhdr`, valid/invalid misc modes, GUS patch path, soundfont path, and unsupported FX path.
