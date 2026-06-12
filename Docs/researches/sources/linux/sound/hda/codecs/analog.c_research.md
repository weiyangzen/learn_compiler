# Research: sources/linux/sound/hda/codecs/analog.c

## Purpose

`analog.c` is the HD-audio codec driver for a family of Analog Devices codecs: AD1882/AD1882A, AD1883, AD1884/AD1884A, AD1981HD, AD1983, AD1984/AD1984A/AD1984B, AD1986A, AD1988/AD1988B, and AD1989A/AD1989B. It wraps the generic HDA parser with Analog-specific setup, fixups, EAPD/GPIO handling, beep controls, SPDIF source selection controls, codec ID dispatch, and module registration.

The file does not implement a full parser from scratch. Most PCM, mixer, jack, and power behavior is delegated to the generic HDA codec layer after this driver supplies codec-family quirks, preferred DAC routes, pin overrides, and custom controls.

## Important APIs/Data Structures

- `struct ad198x_spec` is the private codec state stored in `codec->spec`. It embeds `struct hda_gen_spec gen` and adds the selected model, SPDIF mux path indices, current mux selection, EAPD node, optional beep amp value, SPDIF mux connection count, and cached GPIO data.
- `alloc_ad_spec()` allocates `ad198x_spec`, assigns `codec->spec`, and initializes the embedded generic spec with `snd_hda_gen_spec_init()`.
- `ad_codec_probe()` is the top-level probe dispatcher. It records `id->driver_data` into `spec->model` and calls the model-specific probe for AD1882, AD1884, AD1981, AD1983, AD1986A, or AD1988-family codecs.
- `ad198x_parse_auto_config()` sets Analog-specific codec flags (`spdif_status_reset`, `no_trigger_sense`, `no_sticky_stream`), chooses independent headphone behavior, enables automatic stereo-mix policy when unset, parses BIOS pin defaults with `snd_hda_parse_pin_defcfg()`, and then calls `snd_hda_gen_parse_auto_config()`.
- `ad_codec_ops` binds this driver into the HDA core with probe/remove/build/init/unsolicited-event/suspend/power callbacks.
- The fixup tables (`ad1986a_fixups`, `ad1981_fixups`, `ad1988_fixups`, `ad1884_fixups`) and quirk/model tables provide machine-specific pin overrides, amp-cap overrides, EAPD policy, GPIO mute policy, and init verbs.
- Optional beep support is compiled under `CONFIG_SND_HDA_INPUT_BEEP`; `ad_beep_mixer`, `set_beep_amp()`, and `create_beep_ctls()` create Analog-specific beep volume/switch controls when a probe path records a beep amp.
- SPDIF mux controls are implemented with `ad1983_auto_smux_mixer` and `ad1988_auto_smux_mixer`, each exposing an `IEC958 Playback Source` enum.

## Control Flow

Module registration exposes `snd_hda_id_analog` to the HDA bus. When a matching codec is probed, `ad_codec_probe()` allocates the private spec, records the model, and dispatches to a model-specific probe.

Each model probe fills in generic-parser hints and then parses automatic pin configuration:

- `ad1986a_probe()` marks EAPD as inverted, configures mixer and beep nodes, disables shared output streams because of a hardware problem, supplies fixed preferred DAC/pin pairs, enables amp-based auto-mute, applies selected fixups before parsing, calls `ad198x_parse_auto_config(codec, false)`, and then applies probe-stage fixups.
- `ad1983_probe()` sets mixer/beep nodes, overrides two connection lists to reduce parser confusion from loopback routes, parses auto config, and adds a simple SPDIF mux control when the digital output supports two or three connections.
- `ad1981_probe()` sets mixer/beep nodes, applies HP/Lenovo/HP amp and EAPD fixups, parses auto config, optionally adds the AD1983-style SPDIF mux, and applies probe-stage fixups.
- `ad1988_probe()` sets mixer, merge mixer, and beep nodes, applies the `6stack-dig` model fixup if selected, parses with independent headphones enabled, builds AD1988-style fake SPDIF mux paths when available, and applies probe-stage fixups.
- `ad1884_probe()` sets mixer, merge mixer, and beep nodes, applies HP/Lenovo/ThinkPad/DMIC fixups, parses with independent headphones enabled, optionally adds the AD1983-style SPDIF mux, and applies probe-stage fixups.
- `ad1882_probe()` uses AD1884-like mixer/beep setup, parses with independent headphones enabled, and uses the AD1988-style SPDIF mux helper.

After probe, `ad_codec_build_controls()` calls `snd_hda_gen_build_controls()` and then adds optional beep mixer controls. `snd_hda_gen_build_pcms()` supplies PCM construction. `ad_codec_init()` runs generic init and, for AD1988-family codecs with digital outputs, reactivates the stored fake SPDIF paths so the selected IEC958 source state is restored.

Runtime mixer changes can trigger hooks. `ad_vmaster_eapd_hook()` follows virtual-master mute state to write the selected EAPD node. `ad1884_vmaster_hp_gpio_hook()` additionally toggles GPIO1 and delegates to EAPD handling when an EAPD node was found. SPDIF mux `put` callbacks validate enum values, skip unchanged selections, then either write `AC_VERB_SET_CONNECT_SEL` directly for AD1983-style muxes or deactivate/reactivate stored `nid_path` routes for AD1988-style muxes under `codec->control_mutex`.

Suspend calls `ad_codec_suspend()`, which shuts up pins and calls `ad198x_power_eapd()` to place known front/headphone EAPD pins into a power-safe state according to the codec vendor ID and `codec->inv_eapd`.

## Dependencies

The driver depends on kernel module and allocation headers plus the ALSA HDA stack:

- `<sound/hda_codec.h>` for codec IDs, codec operations, verbs, node IDs, pin capabilities, amp values, and module registration.
- `hda_local.h` for helper functions such as codec verb writes, control creation, connection overrides, amp-cap overrides, fixup selection/application, GPIO setup, and path operations.
- `hda_auto_parser.h` for BIOS pin parsing, `auto_pin_cfg`, and auto-parser integration.
- `hda_beep.h` for beep control helpers when input beep support is enabled.
- `hda_jack.h` for unsolicited jack event handling.
- `generic.h` for `hda_gen_spec` and the generic parser/build/init/remove/power helpers.

The code also depends on compile-time options such as `CONFIG_SND_HDA_INPUT_BEEP`; without that option, beep control creation becomes a no-op while probe paths may still set generic beep node hints.

## Integration Points

- `snd_hda_id_analog` maps HDA vendor IDs to `MODEL_*` values, and `MODULE_DEVICE_TABLE(hdaudio, snd_hda_id_analog)` exposes those matches to module autoloading.
- `module_hda_codec_driver(analog_driver)` registers the codec driver with the HDA codec core.
- The generic HDA layer owns most downstream behavior: mixer control generation, PCM generation, initialization, removal, power checks, stream power management, and automatic jack handling.
- Fixup integration uses the standard HDA fixup lifecycle. Pre-probe fixups modify parser inputs or generic-spec flags; probe fixups can inspect parsed auto-configuration; init fixups can emit runtime verbs such as GPIO setup.
- The optional custom controls are registered through `snd_hda_gen_add_kctl()` or `snd_hda_ctl_add()`, so they appear alongside generic ALSA mixer controls.
- Machine-specific quirk tables integrate subsystem vendor/device IDs and model strings with pin override tables and fixup functions.

## Risks

- EAPD polarity is codec- and machine-sensitive. `codec->inv_eapd`, `spec->gen.keep_eapd_on`, `spec->gen.own_eapd_ctl`, and `spec->eapd_nid` must line up or speakers/headphones can remain muted or powered at the wrong time.
- The AD1986A path documents a hardware issue around shared streams. Accidentally re-enabling shared output streams can produce noisy or silent surround output during operations such as volume changes.
- Fixup ordering matters. Several entries chain amp overrides, pin overrides, EAPD setup, or DMIC init verbs; moving a fixup between pre-probe/probe/init phases can change parser results or leave runtime GPIO/EAPD state stale.
- SPDIF mux handling is fragile because AD1988-style muxing uses static fake `nid_path` entries rather than paths discovered entirely by the parser. Path indices, active state, and reactivation during init must remain synchronized.
- Amp-cap overrides intentionally limit mixer input gain to avoid overload. Removing them can expose users to excessive gain on affected Lenovo/HP/AD1884-family systems.
- `ad1884_fixup_hp_eapd()` chooses the EAPD node after parsing based on `line_out_type`; malformed pin defaults or changed parser behavior can make it choose a zero or unintended pin.
- Optional beep support changes control surface depending on configuration. ThinkPad fixup also switches from digital beep to an analog PC-beeper amp value, which is a different path from the normal per-codec `beep_nid` setup.

## Test/Build Signals

- Build coverage should include `CONFIG_SND_HDA_INPUT_BEEP=y` and disabled configurations because `set_beep_amp()` and `create_beep_ctls()` compile differently.
- Probe success is indicated by `ad_codec_probe()` returning zero after the selected model probe completes; failures clean up through `snd_hda_gen_remove()`.
- Useful runtime signals include successful generic control and PCM construction, presence of expected `IEC958 Playback Source` controls only on codecs with supported digital mux topology, and expected beep controls only when `spec->beep_amp` is set and beep support is compiled.
- Suspend/resume validation should check that front/headphone EAPD pins are not left in an audible pop, muted, or power-leaking state for the listed vendor IDs.
- Quirk validation is hardware-specific: affected HP, Lenovo, ASUS, Samsung, Toshiba, PackardBell, and ThinkPad systems should show corrected pin layouts, jack detection polarity, EAPD behavior, GPIO mute behavior, DMIC coefficients, and mixer gain limits.
- AD1988-family validation should include changing the IEC958 source, reinitializing the codec, and confirming that the selected fake path is activated and previous paths are deactivated.
