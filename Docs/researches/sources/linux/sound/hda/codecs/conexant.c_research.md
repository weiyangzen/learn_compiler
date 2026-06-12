# Research: sources/linux/sound/hda/codecs/conexant.c

## Purpose

This file implements the Conexant HDA codec driver for a broad set of CX/SN codecs. It builds on the generic HDA auto-parser and adds Conexant-specific EAPD handling, beep controls, headset detection, OLPC DC-input mode, GPIO/EAPD mute LEDs, many vendor/model pin fixups, amplifier capability overrides, and quirk selection across multiple codec families.

## Important APIs/Data Structures

- `struct conexant_spec`: embeds `struct hda_gen_spec` and stores EAPD pins, parse flags, OLPC DC-mode state, LED GPIO masks, mute LED polarity, and CX11880/SN6140 headset state.
- Optional beep controls: `cxt_beep_mixer`, `set_beep_amp()`, and `cx_auto_parse_beep()`.
- EAPD helpers: `cx_auto_parse_eapd()`, `cx_auto_turn_eapd()`, `cx_auto_vmaster_hook()`, and `cx_auto_vmaster_mute_led()`.
- Headset helpers: `cx_fixup_headset_recog()`, `cx_process_headset_plugin()`, `cx_update_headset_mic_vref()`, `cxt_fixup_headphone_mic()`, and `cxt_fixup_headset_mic()`.
- OLPC helpers and controls: `olpc_xo_update_mic_pins()`, `olpc_xo_automic()`, `olpc_xo_capture_hook()`, `olpc_xo_mixers`, and `cxt_fixup_olpc_xo()`.
- LED helpers: `cxt_setup_mute_led()`, `cxt_update_gpio_led()`, `cxt_gpio_mute_update()`, `cxt_gpio_micmute_update()`, and related fixups.
- Fixup arrays and quirk/model maps: `cxt_fixups`, `cxt5045_fixups`, `cxt5047_fixups`, `cxt5051_fixups`, `cxt5066_fixups`, and associated model tables.
- Driver entry points: `cx_probe()`, `cx_init()`, `cx_suspend()`, `cx_remove()`, and `cx_codec_ops`.

## Control Flow

Probe allocates `conexant_spec`, initializes generic parser state, installs special headset callback handling for CX11880/SN6140, parses EAPD-capable pins, chooses codec-family-specific defaults and fixup tables by vendor ID, installs a dynamic EAPD vmaster hook if needed, applies pre-probe fixups, parses BIOS pin defaults with any requested parse flags, adds beep controls if configured, runs generic auto-config parsing, enables sync writes if required for resume stability, and applies probe-stage fixups.

Initialization calls generic HDA init, enables static EAPDs when dynamic EAPD is not in use, initializes GPIO LEDs, applies init-stage fixups, and performs CX11880/SN6140 headset recognition if needed. Suspend and remove both shut down EAPDs to avoid speaker noise. Unsolicited jack events are handled by generic HDA, with selected fixups adding callbacks or gating jacks.

Fixups are action-driven. Pre-probe actions can modify parse flags, pin configs, amp caps, GPIO LED setup, or vendor verbs. Probe actions install hooks, custom paths, controls, or jack gating. Init actions update live pin/LED/headset state.

## Dependencies

- Linux module, delay, slab, and ALSA jack/core APIs.
- ALSA HDA core, local HDA parser, beep, jack, and generic helper headers.
- Helper source includes: `helpers/thinkpad.c` and `helpers/ideapad_hotkey_led.c`.
- Optional `CONFIG_SND_HDA_INPUT_BEEP` for beep mixer controls.

## Integration Points

- Registered through `module_hda_codec_driver(conexant_driver)`.
- Matches many Conexant codec IDs from CX11880/SN6140 through CX20952.
- Generic HDA provides auto-routing, controls, PCMs, stream PM, power checks, jack events, and mixer helpers.
- Platform quirks integrate through PCI SSIDs, codec SSIDs, model names, pin tables, and helper ACPI LED fixups.
- OLPC mode adds user-visible DC Mode and DC Input Bias controls and custom capture/mic autoswitch hooks.

## Risks

- The fixup matrix is large and board-specific; wrong quirk selection can change pins, LEDs, mic mode, or GPIO state on unrelated systems.
- Dynamic EAPD behavior is inferred from the count of EAPD-capable pins, which the file itself notes is a heuristic.
- Vendor verbs for headset recognition on CX11880/SN6140 are hard-coded and timing-sensitive.
- OLPC DC mode intentionally disables normal mic paths and rewrites pin controls based on capture state; regressions can affect recording LEDs and sensor input.
- GPIO LED polarity and masks vary by machine; mistakes invert or disable mute indicators.
- For stable communication, probe may set `codec->bus->core.sync_write` and `allow_bus_reset`; this changes bus behavior beyond this codec instance.

## Test/Build Signals

- Build should cover both `CONFIG_SND_HDA_INPUT_BEEP=y` and unset paths.
- Runtime coverage should include representative codec families: CXT5045, CXT5047, CXT5051, CXT5066/CX20632, CX20722-like defaults, and CX11880/SN6140 headset behavior.
- Board-level tests should verify quirk pin maps, mute and mic-mute LEDs, dock/headphone mic routing, OLPC DC-mode controls, beep control creation, EAPD shutdown on suspend/remove, and S3 resume stability with sync writes.
