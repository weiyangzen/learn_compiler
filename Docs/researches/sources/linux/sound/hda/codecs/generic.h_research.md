# Research: sources/linux/sound/hda/codecs/generic.h

## Purpose

`generic.h` declares the public interface and shared state for the generic HD-audio codec auto-parser implemented in `generic.c`. It gives codec-specific drivers a common `struct hda_gen_spec` layout, path representation, parser flags, runtime state fields, hooks, and exported helper prototypes for building controls, PCMs, jack behavior, power management, LEDs, and cleanup.

## Important APIs and Data Structures

- `struct hda_multi_io` describes a retaskable multi-I/O pin, the DAC connected to it, and the cached input pin-control value.
- `struct nid_path` describes a route through the HDA widget graph. It stores path depth, ordered NIDs, selector indices, multi-connection markers, assigned volume/mute/boost control amp values, and flags for active, pin-enabled, fixed-pin, and stream-enabled state.
- `struct automic_entry` stores an auto-mic candidate pin, its input mux index, and pin attribute.
- `enum { STREAM_MULTI_OUT, STREAM_INDEP_HP }` identifies active playback stream classes.
- `enum HDA_GEN_PCM_ACT_*` defines hook actions for PCM open, prepare, cleanup, and close.
- `struct badness_table` defines scoring penalties for DAC/path assignment tradeoffs.
- `struct hda_gen_spec` is the central generic-parser state object. It stores PCM stream names/templates, active stream state, `struct hda_multi_out`, digital outputs, ADCs, input muxes, channel counts, generated PCM records, auto pin config, generated controls, DAC/ADC inventories, path indices, auto-mic state, jack/automute status, parser flags, runtime flags, masks, badness tables, loopback state, multi-I/O entries, hooks, and optional LED class devices.

Public functions declared here include:

- Lifecycle: `snd_hda_gen_spec_init()`, `snd_hda_gen_init()`, `snd_hda_gen_remove()`.
- Path management: `snd_hda_get_path_idx()`, `snd_hda_get_path_from_idx()`, `snd_hda_add_new_path()`, `snd_hda_activate_path()`.
- Control and parse/build: `snd_hda_gen_add_kctl()`, `snd_hda_gen_parse_auto_config()`, `snd_hda_gen_build_controls()`, `snd_hda_gen_build_pcms()`.
- Jack behavior: `snd_hda_gen_hp_automute()`, `snd_hda_gen_line_automute()`, `snd_hda_gen_mic_autoswitch()`, `snd_hda_gen_update_outputs()`.
- Power and shutdown: `snd_hda_gen_check_power_status()`, `snd_hda_gen_path_power_filter()`, `snd_hda_gen_stream_pm()`, `snd_hda_gen_fix_pin_power()`, `snd_hda_gen_shutup_speakers()`.
- LED helpers: `snd_hda_gen_add_mute_led_cdev()` and `snd_hda_gen_add_micmute_led_cdev()`.

## Control Flow

This header does not execute control flow itself, but it defines the state transitions used by the generic parser. A codec driver allocates and initializes `struct hda_gen_spec`, optionally sets flags, hooks, preferred DACs, stream templates, or badness tables, and then calls the parse/build/init sequence.

During parsing, fields such as `autocfg`, `all_dacs`, `all_adcs`, `paths`, `out_paths`, `input_paths`, `multi_io`, and automute flags are populated. During control and PCM build, `kctls`, stream template pointers, stream names, and `pcm_rec[]` are consumed to register ALSA-visible objects. During runtime init and jack events, fields such as `cur_mux`, `active_streams`, `hp_jack_present`, `line_jack_present`, `speaker_muted`, `line_out_muted`, path active flags, and power-related path flags are updated.

The hook fields provide control-flow extension points. Codec drivers can run custom initialization, replace or augment automute behavior, synchronize capture controls, and observe PCM playback/capture lifecycle actions.

## Dependencies

The header depends on `linux/leds.h` for LED class device declarations and `hda_auto_parser.h` for auto pin configuration constants and structures. It forward-declares `struct hda_jack_callback` and uses HDA/ALSA types such as `hda_nid_t`, `struct hda_codec`, `struct hda_pcm_stream`, `struct hda_pcm`, `struct hda_multi_out`, `struct hda_input_mux`, `struct hda_loopback_check`, `struct hda_amp_list`, `struct snd_array`, `struct snd_kcontrol_new`, and `struct snd_pcm_substream`.

## Integration Points

`generic.h` is the contract consumed by generic-capable codec drivers and by the implementation in `generic.c`. The exported helper prototypes are suitable for assignment into `struct hda_codec_ops` members, while the fields of `struct hda_gen_spec` let codec-specific code provide policy before parsing.

The structure integrates with ALSA controls through dynamic kcontrol storage, vmaster state, LED mute hooks, input mux state, and capture synchronization hooks. It integrates with PCM through stream name buffers, stream template pointers, active stream tracking, and PCM lifecycle hooks. It integrates with HDA topology through NID arrays, path indices, badness tables, preferred DAC pairs, and power filter state.

## Risks

`struct hda_gen_spec` is broad and stateful; many fields are parser inputs before `snd_hda_gen_parse_auto_config()` and parser outputs afterward. Mis-setting flags such as `no_primary_hp`, `no_multi_io`, `hp_mic`, `add_stereo_mix_input`, `power_down_unused`, or `suppress_vmaster` can change user-visible controls and routing.

Path indices are one-based, with zero meaning invalid. Code that treats them as direct array indices can access the wrong path. The path depth is capped by `MAX_NID_PATH_DEPTH`, so codec topologies deeper than the cap cannot be represented.

Several bitfields are only valid in certain modes. For example, `mute_bits` is only meaningful with `auto_mute_via_amp`, dynamic ADC fields only matter with `dyn_adc_switch`, and LED fields depend on the LED configuration path. External users must honor those mode relationships.

The hook pointers allow codec-specific behavior but can break generic assumptions if they fail to preserve path, mute, mux, or power state expected by the common helpers.

## Test and Build Signals

Build signals include successful compilation of any codec driver including this header, no type mismatch against `generic.c`, and correct availability of LED and auto-parser types under the selected kernel configuration.

Runtime signals are indirect: generic parser users should successfully parse auto pin configs, build controls and PCMs, initialize paths, process jack events, and remove specs without leaks or stale pointers. Header-level changes should be tested against analog-output codecs, digital-only codecs, auto-mic systems, multi-I/O systems, independent-headphone systems, and LED mute integrations.
