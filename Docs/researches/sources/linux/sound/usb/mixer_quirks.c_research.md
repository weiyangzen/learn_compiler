# Research: sources/linux/sound/usb/mixer_quirks.c

## Purpose

`mixer_quirks.c` is the USB-audio mixer quirk hub. It creates ALSA mixer, card, PCM, and hwdep controls for devices whose descriptors are incomplete, misleading, or insufficient for their vendor features, and it applies selected feature-unit adjustments after generic mixer parsing.

## Important APIs/Data Structures

- `snd_usb_mixer_apply_create_quirk()` is the main create-time dispatcher keyed by `mixer->chip->usb_id`.
- `snd_usb_mixer_resume_quirk()`, `snd_usb_mixer_rc_memory_change()`, and `snd_usb_mixer_fu_apply_quirk()` are exported follow-up hooks for resume, class memory-change events, and generic feature-unit controls.
- `struct std_mono_table` plus `snd_create_std_mono_ctl_offset()`, `snd_create_std_mono_ctl()`, and `snd_create_std_mono_table()` build standard UAC mono controls for devices such as Fast Track Ultra and Ebox-44.
- `add_single_ctl_with_resume()` wraps a custom `snd_kcontrol_new` in a `usb_mixer_elem_list`, gives it an optional resume callback, and registers it with `snd_usb_mixer_add_list()`.
- Device-specific tables encode remote-control packet formats, Native Instruments controls, Ebox-44 controls, RME rates/status fields, Babyface Pro register layouts, RME Digiface register masks, and Pioneer DJM option sets.

## Control Flow

Create-time flow starts by initializing Sound Blaster remote-control support when the USB ID matches `rc_configs`. It then enters a large USB-ID switch that delegates to either local creators or specialized modules: Tascam US-16x08, older and newer Focusrite paths, FCP devices, and Presonus Studio devices all leave this file through included headers.

Local create paths follow a common pattern: allocate a mixer element or list item, fill control metadata and private state, create an ALSA kcontrol, install a private-free callback, optionally initialize hardware state, and add the control. Runtime `get` callbacks usually read cached `private_value` or issue vendor/class control reads; `put` callbacks validate the requested item, update cached state, send USB control messages, and return ALSA's changed flag. Resume callbacks replay cached state for controls backed by vendor commands.

The remote-control path creates an exclusive hwdep device, allocates a control URB, parses incoming bytes in `snd_usb_soundblaster_remote_complete()`, wakes readers, and notifies mixer controls when a remote mute code or jack-memory event affects mute state.

Feature-unit quirk flow runs after generic mixer control creation. It can replace dB TLV scaling for AudioQuest DragonFly, detect MV-SILICON linear-volume variants, mark playback/capture minimum values as mute based on quirk flags, replace TLV callbacks with linear scaling, and normalize Plantronics headset control names.

## Dependencies

The file depends on ALSA control, hwdep, info, and TLV APIs; USB class and vendor control transfers; input-handler APIs for DualSense jack reporting when `CONFIG_INPUT` is reachable; HDA verb constants for Realtek dock jack sensing; and shared USB-audio internals from `usbaudio.h`, `mixer.h`, `helper.h`, `power.h`-style lock helpers, and device-specific mixer headers.

## Integration Points

Generic USB-audio mixer creation calls `snd_usb_mixer_apply_create_quirk()` to add extra controls or bypass broken descriptors for matching devices. Generic resume handling calls `snd_usb_mixer_resume_quirk()` for device-level fixups and individual custom controls replay their state through `usb_mixer_elem_list.resume`. The generic mixer notifies `snd_usb_mixer_rc_memory_change()` on class memory-change events, and feature-unit parsing calls `snd_usb_mixer_fu_apply_quirk()` before exposing final control names and TLV behavior.

## Risks

Most behavior is reverse-engineered and keyed by exact USB IDs, so similar devices can be missed while incorrectly matched variants may receive invalid vendor commands. Many controls cache state in `kcontrol->private_value`; failed USB writes after cache updates can leave software state ahead of hardware. Some paths intentionally ignore initialization errors or use hardcoded assumptions, such as Mbox sample rate and Micro II endpoint layout. The dispatcher is broad, so regressions can affect unrelated devices if helper semantics or private-value packing are changed.

## Test/Build Signals

Build coverage should include `CONFIG_SND_USB_AUDIO`, `CONFIG_INPUT` enabled and disabled, and the included vendor mixer modules. Useful runtime signals are successful ALSA control enumeration for each matching USB ID, no probe-time allocation leaks on early errors, suspend/resume state replay, `amixer` get/put behavior for custom controls, hwdep reads for Sound Blaster remotes, and jack notifications for DualSense, Dell, and HP dock paths.
