# Research: sources/linux/sound/hda/common/codec.c

## Purpose
`codec.c` is the central common codec layer for ALSA HD-audio. It wraps low-level `hdac_device` verb execution, caches codec topology and pin state, owns codec lifetime registration/unregistration, provides mixer/SPDIF/PCM helpers for codec drivers, and coordinates runtime/system power-management behavior.

## Important APIs/data structures
- Verb execution: `codec_exec_verb()`, `call_exec_verb()`, and `snd_hda_sequence_write()` route codec verbs through the bus command mutex and power-management guards.
- Connection cache: private `struct hda_conn_list` backs `snd_hda_get_conn_list()`, `snd_hda_get_connections()`, `snd_hda_override_conn_list()`, and recursive `snd_hda_get_conn_index()`.
- Pin and widget caches: `codec->wcaps`, `codec->init_pins`, `codec->driver_pins`, and optional `codec->user_pins` are populated by `read_widget_caps()` and `read_pin_defaults()`, then accessed through `snd_hda_codec_get_pincfg()`, `snd_hda_codec_set_pincfg()`, and pin-target helpers.
- Stream cache: private `struct hda_cvt_setup` records converter NID, stream tag, channel, format, active, and dirty state for `snd_hda_codec_setup_stream()` and cleanup paths.
- Mixer/control helpers: amp update/init functions, `snd_hda_ctl_add()`, `snd_hda_add_new_ctls()`, virtual master helpers, input mux helpers, and enum helpers provide common ALSA kcontrol behavior.
- Digital audio helpers: `struct hda_spdif_out` arrays are managed by `snd_hda_create_dig_out_ctls()`, SPDIF assign/unassign helpers, input SPDIF controls, and multi-output analog/digital preparation helpers.
- Lifecycle/PM exports: `snd_hda_codec_device_init()`, `snd_hda_codec_device_new()`, `snd_hda_codec_register()`, `snd_hda_codec_cleanup_for_unbind()`, `snd_hda_codec_shutdown()`, and `hda_codec_driver_pm`.

## Control flow
Codec creation starts in `snd_hda_codec_new()`, which allocates with `snd_hda_codec_device_init()` and then initializes the device with `snd_hda_codec_device_new()`. Initialization installs `codec_exec_verb()`, initializes sysfs, reads widget caps and pin defaults, powers the function group to D0, creates proc and hwdep entries, and optionally registers an ALSA `snd_device`.

PCM setup is split between codec and controller. Codec drivers create `struct hda_pcm` entries with `snd_hda_codec_pcm_new()` and their build callbacks. `snd_hda_codec_parse_pcms()` fills default stream callbacks and supported formats, and `snd_hda_codec_build_pcms()` assigns device numbers and calls the controller-side `snd_hda_attach_pcm_stream()`. During prepare, `snd_hda_codec_prepare()` runs the codec stream callback and purges dirty inactive converter streams.

Stream programming writes converter stream/channel IDs and formats only when cached values change. Cleanup either clears the active flag for later purging or writes zero stream/format immediately when forced, `no_sticky_stream` is set, or suspend cleanup is running.

Power flow is centered on `hda_call_codec_suspend()` and `hda_call_codec_resume()`. Suspend calls driver suspend, optionally cleans streams, powers widgets/function group down through `hda_set_power_state()`, and updates accounting. Resume marks regmap dirty, powers up, restores muted pins, applies init verbs, marks jacks dirty, calls driver resume or default init/regmap sync, then reports jack state and restarts jack polling.

## Dependencies
This file depends heavily on ALSA core and HDA core headers: `<sound/hda_codec.h>`, `<sound/hda_hwdep.h>`, `<sound/hda_component.h>`, `<sound/core.h>`, `<sound/jack.h>`, and `<sound/tlv.h>`. Local dependencies are `hda_local.h`, `hda_beep.h`, and `hda_jack.h`. It calls lower-level `snd_hdac_*` bus, regmap, stream, and power helpers, and it expects codec drivers to provide `struct hda_codec_driver` ops such as `init`, `build_controls`, `build_pcms`, `suspend`, `resume`, `stream_pm`, and optional power hooks.

## Integration points
- `controller.c` supplies the bus command callbacks and PCM attachment used by codec setup.
- `hwdep.c` and `proc.c` are initialized from codec creation through `snd_hda_create_hwdep()` and `snd_hda_codec_proc_new()`.
- `jack.c` is driven from codec PM, shutdown, and jack polling paths through dirty marking, polling, and report sync calls.
- Codec vendor drivers rely on the exported helpers for fixups, controls, PCM descriptions, pin control, SPDIF, multi-output routing, GPIO, and power-save configuration.
- The device model integrates through `snd_hdac_device_init()`, ALSA `snd_device_new()`, runtime PM, and `hda_codec_driver_pm`.

## Risks
- Verb execution fallback and bus reset behavior is sensitive: `codec_exec_verb()` may retry after `-EAGAIN`, and bad response handling can reset the bus or switch command mode in the controller.
- Connection-list pointers returned by `snd_hda_get_conn_list()` are not protected against concurrent override; callers must serialize if reconfiguration can run.
- Pin config priority is user override, driver override, then hardware init value. Reconfiguration code must preserve that ordering or user-visible pin behavior changes.
- Stream cache dirtiness is global across codecs on the bus for matching stream tags and widget types; mistakes can leave stale converters active or clear another codec's stream.
- Power-down deliberately adds depop delays and sometimes suppresses response fallback; changing PM timing can introduce audio pops or unreliable suspend/resume.
- SPDIF controls share cached status, hardware bits, follower digital outputs, and analog duplication state behind `spdif_mutex`; races or missing notifications can expose stale IEC958 state.
- `snd_hda_lock_devices()` uses `card->shutdown` as a pseudo lock during reset/reconfiguration, so errors here can block active control or PCM users unexpectedly.

## Test/build signals
- Build coverage comes from `CONFIG_SND_HDA_CODEC`, `CONFIG_PM`, `CONFIG_SND_HDA_RECONFIG`, `CONFIG_SND_HDA_INPUT_BEEP`, `CONFIG_SND_PROC_FS`, and hwdep/proc related options.
- Runtime signals include successful codec probe/configure, populated `/proc/asound/card*/codec#*`, ALSA mixer controls, PCM device creation, and stable suspend/resume with jack state restoration.
- Regression checks should exercise analog playback/capture prepare/cleanup, SPDIF enable/default controls, jack polling/unsolicited paths, runtime autosuspend, codec reset/reconfiguration, and bus response fallback.
