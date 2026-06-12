# Research: sources/linux/sound/hda/common/jack.c

## Purpose
`jack.c` implements common HD-audio jack detection, jack table management, ALSA jack kcontrol creation, unsolicited event dispatch, polling, gating, key/button reporting, and DP-MST device-entry aware jack state.

## Important APIs/data structures
- `is_jack_detectable()` checks codec-level disable flags, pin presence-detect capability, default-config no-presence bit, unsolicited capability, and polling fallback.
- Jack table APIs manage `struct hda_jack_tbl` entries stored in `codec->jacktbl`.
- Detection APIs include `snd_hda_jack_pin_sense()`, `snd_hda_jack_detect_state_mst()`, and `snd_hda_jack_detect_enable_callback_mst()`.
- Reporting APIs include `snd_hda_jack_report_sync()`, `snd_hda_jack_unsol_event()`, and `snd_hda_jack_poll_all()`.
- Kcontrol APIs include `snd_hda_jack_add_kctl_mst()` and `snd_hda_jack_add_kctls()`.
- Relationship APIs include `snd_hda_jack_set_gating_jack()`, `snd_hda_jack_bind_keymap()`, and `snd_hda_jack_set_button_state()`.

## Control flow
Codec setup creates jack table entries and ALSA jack devices. If the port is physically detectable and polling is not active, detection enable writes `AC_VERB_SET_UNSOLICITED_ENABLE` with the table tag. Phantom jacks are created for fixed/internal or nondetectable ports and report present without hardware pin-sense reads.

When a jack status is needed, `jack_detect_update()` refreshes dirty entries by reading pin sense, applying inverted-detect quirks, honoring phantom state, and masking gated jacks when their gating jack is unplugged. `snd_hda_jack_report_sync()` first updates all dirty entries, then reports stable state and momentary button releases to ALSA jack core.

Unsolicited events extract the tag and optional DP-MST device entry, find the table entry, mark the relevant entry dirty, call registered callbacks, and synchronize reports. Polling iterates dirty non-phantom entries, detects changed plug state, invokes callbacks, and reports once if any state changed.

## Dependencies
The file depends on ALSA core/control/jack support, public HDA codec types, and local `hda_local.h`, `hda_auto_parser.h`, and `hda_jack.h`. It uses pin-default helpers, pin capability queries, codec read/write helpers, and auto-parser output.

## Integration points
- `codec.c` calls dirty marking, polling, report sync, and table cleanup during resume, delayed polling, and unbind.
- Codec drivers call detection/kctl APIs while building controls and may register callbacks for routing changes.
- ALSA jack core receives `snd_jack_new()`, `snd_jack_report()`, key mappings, and private cleanup hooks.
- Auto-parser results feed `snd_hda_jack_add_kctls()` to create jack controls for all discovered pins.

## Risks
- DP-MST support shares tags among entries with the same NID but distinct device IDs; incorrect device ID handling can report the wrong monitor/jack.
- Gating relationships require updating both gating and gated entries in the right order to avoid stale reports.
- `block_report` suppresses userspace reporting during transitions; callers must clear it appropriately.
- Button state is reported and immediately released on sync; missed sync calls can lose or delay key events.
- `snd_hda_jack_tbl_clear()` frees callback lists and ALSA jack devices; callbacks must not retain table pointers beyond their lifetime.

## Test/build signals
- Runtime signals include jack controls with expected names, correct phantom suffixes, unsolicited plug/unplug events, polling behavior when no unsolicited support exists, gated jack behavior, headset button key reports, and DP-MST jack state per device entry.
- Build signals include successful compilation with auto-parser and ALSA jack support.
