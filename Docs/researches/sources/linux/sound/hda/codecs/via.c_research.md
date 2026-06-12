# Research: sources/linux/sound/hda/codecs/via.c

## Purpose

`via.c` is the ALSA HD-audio codec driver for VIA VT17xx, VT18xx, VT20xx, and related codecs. It identifies VIA codec families, applies family-specific vendor verbs and topology overrides, delegates most routing and controls to the generic HDA parser, and adds VIA-specific power, beep, jack polling, and quirk behavior.

## Important APIs and Data Structures

- `enum VIA_HDA_CODEC` names supported families such as `VT1708`, `VT1709`, `VT1708S`, `VT1702`, `VT1718S`, `VT1716S`, `VT2002P`, `VT1812`, `VT1802`, `VT1705CF`, `VT1808`, and `VT3476`.
- `struct via_spec` embeds `struct hda_gen_spec` and adds digital-mic state, codec type, analog low-current state, VT1708 jack-polling state, and jack-detect control state.
- `via_new_spec()` allocates the spec, initializes generic parser defaults, sets independent headphone and EAPD behavior, and enables unused-path power-down policy.
- Probe helpers such as `probe_vt1708()`, `probe_vt1708S()`, `probe_vt1702()`, `probe_vt1718S()`, `probe_vt1716S()`, `probe_vt2002P()`, `probe_vt1812()`, and `probe_vt3476()` set mixer NIDs, override amp caps, add vendor verbs, and call `via_parse_auto_config()`.
- Controls include `via_pin_power_ctl_enum`, VT1708 `Jack Detect`, VIA beep mixers, VT1716S digital mic controls, and mono-out mute.
- `via_codec_ops` supplies probe, remove, control/PCM build, init, unsolicited event, suspend/resume, power-status, and stream-PM callbacks.

## Control Flow

`via_probe()` allocates `struct via_spec` and dispatches by `id->driver_data`. Each family probe applies fixed setup, then calls `via_parse_auto_config()`. That parser sets VIA-specific badness tables, parses BIOS pin config with `snd_hda_parse_pin_defcfg()`, optionally discovers a beep widget, invokes `snd_hda_gen_parse_auto_config()`, adds the dynamic power-control mixer, and initially disables widget PM for compatibility.

Runtime init forces analog low-current state refresh, calls generic init, and updates VT1708 headphone polling. Playback hooks, power-status checks, and dynamic power-control writes all call `analog_low_current_mode()`, which decides whether to send vendor low-current verbs based on loopback mute state and active streams. VT1708 can enable delayed jack polling for headphone detection. Suspend stops VT1708 polling and shuts up VT1802 pins; resume delays briefly, initializes the codec, and syncs regmap.

## Dependencies

The driver depends on ALSA HDA codec APIs, `hda_local.h`, `hda_auto_parser.h`, `hda_jack.h`, and the generic HDA parser in `generic.h`. It uses common helpers from `auto_parser.c` for pin parsing, verb lists, and fixups. Optional beep controls depend on `CONFIG_SND_HDA_INPUT_BEEP`.

## Integration Points

The `snd_hda_id_via` table maps HDA codec IDs to family probes and exports an `hdaudio` module alias. `module_hda_codec_driver(via_driver)` registers with the common binding layer. The generic parser owns most PCM/control construction through `snd_hda_gen_*`, while VIA-specific callbacks are installed through `spec->gen` hooks and `via_codec_ops`.

## Risks

Many paths use vendor-specific undocumented verbs and topology overrides, so small changes can break individual codec families. Low-current mode depends on analog loopback mute and stream accounting; a wrong decision can cause pops, silence, or excess power use. VT1708 jack detection relies on polling and must be stopped on remove/suspend. Fixups for VT2002P-compatible machines are subsystem-ID sensitive and can affect speakers, internal mic boost, or power-save behavior.

## Test and Build Signals

Build signals include a successful `snd-hda-codec-via` style module build and an `hdaudio` device table containing the listed VIA IDs. Runtime signals include the expected codec name, generic mixer/PCM controls, `Dynamic Power-Control`, family-specific controls such as VT1708 `Jack Detect` or VT1716S digital mic controls, working jack events, no right-channel 24-bit playback on VT1708 because playback is limited to S16, and correct suspend/resume without jack-poll work leaks.
