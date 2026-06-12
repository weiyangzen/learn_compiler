# Research: sources/linux/sound/pci/ac97/ac97_codec.c

## Purpose

`ac97_codec.c` is the core ALSA implementation for Audio Codec '97 and MC'97 modem codecs. It creates AC97 bus and codec devices, wraps low-level bus read/write callbacks with register caching and validity checks, identifies and patches codecs, builds ALSA mixer controls, determines supported rates, manages power/suspend/resume, exposes proc integration hooks, and applies board-specific mixer quirks.

## Important APIs and Data Structures

- Exported APIs include `snd_ac97_write()`, `snd_ac97_read()`, `snd_ac97_write_cache()`, `snd_ac97_update()`, `snd_ac97_update_bits()`, `snd_ac97_get_short_name()`, `snd_ac97_bus()`, `snd_ac97_mixer()`, `snd_ac97_suspend()`, `snd_ac97_resume()`, `snd_ac97_update_power()` when power saving is enabled, and `snd_ac97_tune_hardware()`.
- Codec matching uses `struct ac97_codec_id`, `snd_ac97_codec_id_vendors[]`, and `snd_ac97_codec_ids[]`, with patch hooks included from `ac97_patch.c`.
- Register access state is held in `struct snd_ac97` fields such as `regs`, `reg_accessed`, `reg_mutex`, `page_mutex`, `caps`, `ext_id`, `ext_mid`, `scaps`, `flags`, `rates`, and codec-specific `spec` data.
- Mixer controls use `struct snd_kcontrol_new`, AC97 control macros, enum tables, TLV dB scales, and helper constructors such as `snd_ac97_cnew()`, `snd_ac97_cmix_new_stereo()`, and `snd_ac97_cvol_new()`.
- Power handling uses `struct ac97_power_reg`, `power_regs[]`, `power_up`, optional delayed work, and AC97 powerdown/extended-status bits.

## Control Flow

Controller drivers first create a bus with `snd_ac97_bus()`, providing hardware read/write/reset/wait/init callbacks. They then call `snd_ac97_mixer()` with a codec template. The mixer constructor allocates `struct snd_ac97`, attaches it to the bus slot, initializes mutexes and optional power work, reads PCI subsystem IDs when available, resets or waits for codec access, reads vendor IDs, validates audio/modem capability, powers up required sections, enables extended features, determines rate masks, runs bus-specific init, resolves codec names and patch hooks, builds audio or modem controls, initializes proc entries, registers the ALSA codec device, and returns the codec pointer.

Register writes flow through validity checks before calling bus callbacks. Cached writes update `ac97->regs` and `reg_accessed`; update helpers compare old and new values to avoid unnecessary hardware writes. AC97 2.3 paged controls save and restore `AC97_INT_PAGING` around control reads/writes.

`snd_ac97_mixer_build()` probes each standard register for existence and resolution, then creates ALSA controls for master, headphone, surround, center/LFE, tone, beep, line/CD/video/aux, PCM, capture, mic, general-purpose, 3D, SPDIF, chip-specific, and EAPD controls as applicable. Modem build configures GPIO/modem registers and adds modem switches.

Rate determination writes candidate values to AC97 rate registers and records the rates that stick, with special handling for VRA, DRA, SPDIF, and bus clock scaling. Suspend and powerdown mute outputs and set power bits; resume resets or wakes the codec, runs init and patch resume callbacks, restores cached registers, and restores IEC958 state.

Hardware tuning runs after mixer creation to rename, remove, bind, or alter controls for board-specific layouts such as headphone-only master, swapped outputs, AD shared mic routing, Realtek jack detection, inverted EAPD, and mute LED behavior.

## Dependencies

This file depends on Linux delay, PCI, module, mutex, workqueue/power-save support, ALSA core/PCM/TLV/AC97/asoundef/initval headers, `ac97_id.h`, and the included `ac97_patch.c` implementation. It also depends on controller-provided `struct snd_ac97_bus_ops` callbacks for actual codec bus I/O.

## Integration Points

Many PCI drivers selected by `sound/pci/Kconfig` use this module through `SND_AC97_CODEC`. The `sound/pci/ac97/Makefile` links it with `ac97_pcm.o` and optional `ac97_proc.o`. The ALSA control core receives generated mixer controls, the device core receives AC97 codec devices on `ac97_bus_type`, procfs receives bus/codec diagnostics through helpers, and PCI subsystem IDs drive quirk matching.

## Risks

Codec probing writes test values into hardware registers; invalid register filters and restore paths must be correct to avoid hangs or lost user state. `snd_ac97_read_cache()` has the `set_bit()` line commented out, so cache-read behavior relies on surrounding writers setting access bits. Power management must balance click-noise avoidance with real powerdown, and delayed work must be canceled before free. The file includes `ac97_patch.c` directly, so patch function ordering and static symbol scope are tightly coupled. Quirk functions rename or remove controls by string, which can fail if control creation changed earlier. Mutex discipline matters: `snd_ac97_update_bits_nolock()` is safe only when callers already hold `reg_mutex`.

## Test/Build Signals

Build signals include successful `snd-ac97-codec` linking with `ac97_pcm.o`, optional procfs objects, and all patch functions referenced by the codec tables. Runtime signals include valid codec ID detection, card component strings like `AC97a:<id>` or `AC97m:<id>`, mixer controls matching probed hardware capabilities, supported rate masks matching codec behavior, suspend/resume preserving cached mixer/SPDIF state, power-save transitions without use-after-free work, and board quirks applying without missing-control errors.
