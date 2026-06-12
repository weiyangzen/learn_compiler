# Research: sources/linux/sound/hda/codecs/generic.c

## Purpose

`generic.c` implements the generic HD-audio codec auto-parser and runtime helper layer. It takes BIOS/firmware pin configuration, discovers usable widget paths, assigns DACs/ADCs, creates mixer controls and PCM devices, initializes pins and streams, and manages automatic jack behavior such as headphone auto-mute and microphone auto-switching.

The file is the implementation companion to `generic.h`: codec-specific drivers can allocate a `struct hda_gen_spec`, set policy flags or hooks, call the parser/build/init helpers, and rely on this file for the common analog, digital, power-management, and jack-retasking behavior.

## Important APIs and Data Structures

- `snd_hda_gen_spec_init()` initializes the dynamic arrays in `struct hda_gen_spec`: control templates, widget paths, loopback amp entries, and the PCM mutex.
- `snd_hda_gen_add_kctl()` appends a dynamically allocated `struct snd_kcontrol_new` template to `spec->kctls`, duplicating the control name so generated controls can be instantiated later.
- `snd_hda_get_path_idx()` and `snd_hda_get_path_from_idx()` convert between a `struct nid_path *` and the one-based path index stored throughout `struct hda_gen_spec`.
- `snd_hda_add_new_path()` parses and stores a route between two NIDs, optionally requiring or excluding an anchor NID.
- `snd_hda_activate_path()` enables or disables a parsed route by selecting connections, initializing amps, muting/unmuting amp paths, and powering widgets as needed.
- `snd_hda_gen_parse_auto_config()` is the central parser entry point. It consumes `struct auto_pin_cfg`, fills path/control/PCM metadata in `struct hda_gen_spec`, and returns `1` for success, `0` when no valid config is found, or a negative error.
- `snd_hda_gen_build_controls()` materializes generated mixer controls, SPDIF controls, vmaster controls, and jack controls.
- `snd_hda_gen_build_pcms()` creates analog, digital, and alternate analog PCM records using the parsed NID assignments.
- `snd_hda_gen_init()` applies verbs and initializes output, input, digital, automute, and power state.
- `snd_hda_gen_remove()` applies free-time fixups and releases the generic spec.
- `snd_hda_gen_update_outputs()`, `snd_hda_gen_hp_automute()`, `snd_hda_gen_line_automute()`, and `snd_hda_gen_mic_autoswitch()` are standard jack event helpers.
- `snd_hda_gen_path_power_filter()`, `snd_hda_gen_stream_pm()`, `snd_hda_gen_fix_pin_power()`, and `snd_hda_gen_check_power_status()` support node power management.
- `snd_hda_gen_shutup_speakers()` force-mutes active output paths during shutdown/suspend safety handling.

The dominant local data structure is `struct nid_path`, held in `spec->paths`. Each path records ordered NIDs, connection selector indices, multi-connection flags, assigned volume/mute/boost controls, and active/pin/stream state. `struct hda_gen_spec` supplies all parser state, including auto pin config, DAC/ADC lists, path indices, mixer state, automute flags, hook callbacks, generated controls, PCM records, and LED support fields.

## Control Flow

Initialization starts with `snd_hda_gen_spec_init()`, then a codec driver typically fills `codec->spec`, optional hooks/quirk flags, and calls `snd_hda_gen_parse_auto_config()`. The parser first reads user hints, requests LED support if needed, normalizes mixer and badness-table defaults, discovers all output DACs, and handles digital-only configurations early.

For analog output, `parse_output_paths()` tries DAC/path assignments under several strategies: hardwired versus flexible paths, multi-I/O ordering, and headphone/speaker role swaps. It evaluates each candidate using badness tables and keeps the best configuration. Once output paths are selected, the parser creates multi-channel controls, output volume/mute controls, headphone/speaker controls, independent headphone controls, loopback controls, headphone-mic support, and input controls.

Input parsing discovers ADCs, builds input mux entries and capture paths, detects dynamic ADC-switch scenarios, creates capture mixers, and adds boost controls. Auto-mute and auto-mic availability are checked after controls and paths exist, because jack callbacks need valid pins, mux indices, and path state.

Digital parsing is handled by `parse_digital()`. It finds digital output converter paths, records the primary SPDIF/HDMI output NID plus follower outputs, and finds a digital input path when a digital input pin is configured.

Build-time control flow is split from parse-time. `snd_hda_gen_build_controls()` registers generated controls, creates SPDIF and vmaster controls, frees the temporary control template array, and adds jack kcontrols. `snd_hda_gen_build_pcms()` then creates up to three PCM records: analog, digital, and alternate analog/capture. PCM open/prepare/cleanup/close callbacks activate stream state, set up HDA streams, handle independent headphone or dynamic ADC cases, and call optional codec hooks.

Runtime initialization in `snd_hda_gen_init()` calls an optional init hook, applies init verbs, restores output/input/digital pin control targets, activates selected paths, restores input mux state, clears stale unsolicited tags on unused pins, syncs pin power controls, runs automute/autoswitch logic, syncs the codec regmap, and checks power state.

Jack events flow through registered callbacks. Headphone and line-out callbacks update cached jack-present flags and call `snd_hda_gen_update_outputs()`, which decides whether to mute speaker, line-out, or headphone paths. Mic autoswitch scans the sorted auto-mic entries from highest-priority external pin to default internal pin and changes the input mux.

## Dependencies

This file includes Linux kernel support headers for allocation, sorting, delays, strings, bit operations, module registration, and LED class devices. ALSA/HDA dependencies include `sound/core.h`, `sound/jack.h`, `sound/tlv.h`, `sound/hda_codec.h`, and local HDA helpers:

- `hda_local.h` for codec verbs, amp helpers, PCM helpers, SPDIF/vmaster helpers, and HDA core utilities.
- `hda_auto_parser.h` for `struct auto_pin_cfg`, pin roles, and auto-parser constants.
- `hda_jack.h` for jack detection and unsolicited-event callbacks.
- `hda_beep.h` for digital beep attachment and power hooks.
- `generic.h` for the public generic-parser structures and prototypes.

The module registers a generic HDA codec driver with an HDA device table and `module_hda_codec_driver()`.

## Integration Points

Codec drivers integrate by using the exported functions as `hda_codec_ops` callbacks: parse auto-config during probe, then use `snd_hda_gen_build_controls`, `snd_hda_gen_build_pcms`, `snd_hda_gen_init`, `snd_hda_gen_remove`, and optionally `snd_hda_gen_check_power_status`.

The parser integrates with ALSA controls by generating `struct snd_kcontrol_new` entries, vmaster controls, jack kcontrols, capture source controls, jack mode enums, automute mode enums, and LED-marked mute controls. It integrates with ALSA PCM creation through `snd_hda_codec_pcm_new()` and stream operation callbacks.

Jack integration is through `snd_hda_jack_detect_enable_callback()` and jack state reads. Power integration is through path state, `codec->power_filter`, node power verbs, beep power hooks, and stream power state updates. Digital integration is through SPDIF control creation and digital output/input NID assignment.

Codec-specific customization is intentionally hook-based: `init_hook`, `automute_hook`, capture sync hook, PCM playback/capture hooks, and jack-specific automute/autoswitch hooks let codec drivers override selected behavior without replacing the whole generic parser.

## Risks

Path parsing has tight depth and topology assumptions. `MAX_NID_PATH_DEPTH` bounds recursion, but unusual codec graphs can still produce no path or a high-badness fallback. Incorrect `idx[]` or `multi[]` handling would select the wrong mux input and silently route audio incorrectly.

Control generation is stateful. `snd_hda_gen_build_controls()` frees `spec->kctls` after registering controls, so later code must not expect the temporary templates to remain available. `snd_hda_gen_add_kctl()` can leak a partially appended control name failure as a parse/build error surface if callers do not abort correctly.

Auto-mute and auto-mic depend on reliable jack detection. The code has suppression hints and detectability checks, but wrong BIOS pin defaults or retasked pins can cause muted outputs or wrong capture source selection. The headphone-mic and multi-I/O paths are especially sensitive because pins can switch direction.

Power management depends on active path bookkeeping. A missed `path->active`, `pin_enabled`, or `stream_enabled` update can power down a needed widget or keep unused widgets on. The code also assumes known codecs tolerate widget state handling in D3.

The output parser chooses the lowest badness result across multiple heuristics. Changes to badness weights, preferred DACs, or HP/speaker swapping can affect many codecs because this file is shared infrastructure.

## Test and Build Signals

Useful build signals are successful compilation of the generic HDA codec module and no unresolved exported symbols from this file. Configuration must include the HDA codec infrastructure and any optional LED/proc/beep dependencies used by the selected build.

Runtime signals include successful auto-config parsing, expected mixer controls, created analog/digital PCM devices, correct jack kcontrols, and stable init/resume behavior. Kernel logs from `codec_dbg`, `codec_info`, `codec_warn`, and `codec_err` are important for path selection, missing DACs, invalid BIOS pin configs, too many DACs, and ELD/digital path setup.

Behavioral tests should cover speaker/headphone auto-mute, line-out auto-mute, internal/external mic autoswitch, capture mux changes while streaming, independent headphone playback, digital output/input creation, suspend/resume, power-save-node operation, shutdown speaker muting, and codecs that use user hints to suppress or alter parser behavior.
