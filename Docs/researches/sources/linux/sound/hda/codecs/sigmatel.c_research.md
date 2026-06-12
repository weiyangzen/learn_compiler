# Research: sources/linux/sound/hda/codecs/sigmatel.c

## Purpose

`sigmatel.c` is the ALSA HD-audio codec driver for SigmaTel, IDT, and related STAC92xx/92HD codec families. It maps many codec IDs and board quirks to family-specific setup, applies pin and verb fixups, then delegates most route, PCM, mixer, jack, automute, and stream behavior to the generic HDA parser.

## Important APIs and Data Structures

- `struct sigmatel_spec` embeds `struct hda_gen_spec` and adds EAPD, beep, headset, GPIO, mute LED, mic LED, stream delay, analog loopback, power-map, ADC powerdown, and SPDIF mux state.
- Family/model enums identify fixup IDs for STAC9200, STAC9205, 92HD73xx, 92HD83xxx, 92HD71Bxx, 92HD95, STAC925x, STAC922x, STAC927x, and STAC9872.
- `stac_probe()` allocates common state and dispatches to family probes such as `probe_stac9200()`, `probe_stac92hd83xxx()`, `probe_stac92hd71bxx()`, and `probe_stac927x()`.
- `stac_parse_auto_config()` is the shared parser path: it calls `snd_hda_parse_pin_defcfg()`, installs generic hooks, runs `snd_hda_gen_parse_auto_config()`, creates beep controls, optional analog loopback, SPDIF mux controls, and initializes the IDT power map.
- GPIO and LED helpers include `stac_gpio_set()`, `stac_update_led_status()`, `stac_vmaster_hook()`, `stac_capture_led_update()`, `find_mute_led_cfg()`, and `stac_setup_gpio()`.
- Power helpers include `stac_toggle_power_map()`, `jack_update_power()`, `stac_init_power_map()`, `stac_capture_pcm_hook()`, and `stac_vref_led_power_filter()`.
- Fixup tables combine `struct hda_pintbl`, `struct hda_verb`, `struct hda_fixup`, `struct hda_model_fixup`, and `struct hda_quirk`.

## Control Flow

The common binding layer calls `stac_probe()`, which allocates `sigmatel_spec` and dispatches by `id->driver_data`. A family probe sets baseline capabilities such as EAPD GPIO, beep NID, mixer NID, power-map nodes, analog loopback control, SPDIF mux labels, stream delays, or ADC powerdown. It then picks model or SSID fixups with `snd_hda_pick_fixup()`, applies pre-probe fixups, calls `stac_parse_auto_config()`, installs proc hooks where applicable, and applies probe-time fixups.

At init, `stac_init()` refreshes user hints, writes GPIO/EAPD state, calls generic initialization, syncs the IDT power map, and powers down inactive ADCs. Playback and capture hooks provide optional startup delays and ADC D0/D3 transitions. Automute calls `stac_update_outputs()`, which combines generic automute with GPIO mute/EAPD updates. Jack callbacks can update the vendor power map for per-port power control.

## Dependencies

The driver depends on Linux PCI and DMI helpers, ALSA jack/LED/HDA APIs, common HDA files such as `auto_parser.c`, `beep.c`, `bind.c`, `hda_jack`, and the generic parser in `generic.h`. It uses vendor-specific verbs including `AC_VERB_IDT_SET_POWER_MAP`, `AC_VERB_IDT_GET_POWER_MAP`, GPIO verbs, EAPD verbs, and family-specific private verbs.

## Integration Points

`snd_hda_id_sigmatel` maps numerous `0x8384....` and `0x111d....` codec IDs to family probes and exports the `hdaudio` device table. `module_hda_codec_driver(sigmatel_driver)` registers `stac_codec_ops` with the common binding layer. Generic HDA code builds most controls and PCMs, while SigmaTel-specific hooks customize automute, mute LEDs, mic LEDs, beep controls, SPDIF muxes, proc output, suspend, and stream power management.

## Risks

This driver is heavily quirk-driven. Broad or reordered subsystem-ID quirks can alter pin layouts, GPIOs, mute LEDs, bass paths, headset detection, or EAPD behavior on unrelated machines. GPIO polarity and DMI mute-LED parsing are hardware-specific. Vendor power-map and ADC powerdown logic can create silence or pop noise if a jack, stream, or VREF LED dependency is missed. The STAC927x long-delay flag is a compatibility workaround; removing it can cause silent output on affected hardware.

## Test and Build Signals

Build signals include successful compilation of the SigmaTel codec module and a populated `hdaudio` module device table. Runtime signals include correct codec family name, `autoconfig` log output, selected fixup log messages, expected beep, SPDIF source, analog loopback, mute LED, mic LED, and automute controls on matching machines, valid suspend behavior that shuts down pins and EAPD GPIO, and clean generic PCM/control construction through `snd_hda_gen_build_pcms()` and `snd_hda_gen_build_controls()`.
