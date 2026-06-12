# Research: sources/linux/sound/hda/codecs/senarytech.c

## Purpose
This file implements the Senarytech SN6186 HDA audio codec driver. It provides generic auto-parser integration, a default pin configuration fixup, EAPD handling, vendor-specific initialization verbs, optional beep controls, GPIO LED setup, and codec driver registration.

## Important APIs/Data Structures
The main structure is `struct senary_spec`, which embeds `struct hda_gen_spec` and tracks EAPD pins, dynamic EAPD behavior, parse flags, mute LED polarity, and GPIO LED masks. Important routines include `senary_probe()`, `senary_init()`, `senary_shutdown()`, `senary_auto_parse_eapd()`, `senary_init_verb()`, `senary_auto_vmaster_hook()`, and optional beep helpers. Tables include `senary_pincfg_default[]`, `senary_fixups[]`, `sn6186_fixups[]`, `senary_codec_ops`, and `snd_hda_id_senary[]`.

## Control Flow
Probe allocates and initializes `senary_spec`, scans codec nodes for EAPD-capable pins, enables generic EAPD ownership, selects fixups for SN6186, defaults to the built-in pin configuration when no quirk is found, and applies pre-probe fixups. It runs the vendor init verb sequence once, installs a vmaster mute hook for EAPD toggling, parses BIOS/default pin config, optionally adds beep controls, and runs the generic auto parser. It also enables HDA bus `sync_write` and bus reset when the controller is not already using sync writes. Init reruns generic init, GPIO LED setup, vendor verbs, static EAPD enablement, and init fixups. Suspend/remove shut off EAPD to reduce noise.

## Dependencies
The file includes ALSA HDA codec, local HDA parser, beep, jack, and generic codec helpers. It depends on generic parser control/PCM construction, HDA fixup APIs, pin capability overrides, EAPD verbs, optional `CONFIG_SND_HDA_INPUT_BEEP`, and HDA bus synchronization flags.

## Integration Points
The module registers ID `0x1fa86186` as `SN6186` through `module_hda_codec_driver()`. Codec ops connect it to ALSA generic control and PCM builders, jack unsolicited events, suspend handling, power checks, and stream power management. The vmaster hook ties Master mute state to EAPD pins.

## Risks
The driver applies a default pin configuration for SN6186 when no specific quirk exists, which may override valid firmware data on untested machines. The vendor init verbs are magic values written to NID `0x1b`; ordering or reuse on other codecs is risky. Enabling bus reset and sync writes changes controller-level behavior to work around resume stalls, so regressions may appear as resume or command timeout issues.

## Test/Build Signals
Build signals include successful compilation with and without beep support. Runtime signals include SN6186 ID matching, application of default pin config, successful generic auto-parser output, EAPD toggling with Master mute, no resume stalls after enabling sync write, jack events, beep controls where supported, and reduced speaker noise during reboot/suspend.
