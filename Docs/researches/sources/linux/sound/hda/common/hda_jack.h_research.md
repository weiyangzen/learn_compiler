# Research: sources/linux/sound/hda/common/hda_jack.h

## Purpose
`hda_jack.h` declares the common HD-audio jack-detection interface. It defines jack table entries, callback records, key mappings, detection helpers, kcontrol creation helpers, unsolicited-event handling, and polling entry points.

## Important APIs/data structures
- `hda_jack_callback_fn` is the callback signature for codec jack events.
- `struct hda_jack_callback` stores NID, DP-MST device ID, callback function, private data, unsolicited response bits, associated jack entry, and linked-list pointer.
- `struct hda_jack_tbl` stores per-jack state: NID, device ID, unsolicited tag, callback list, cached pin sense, dirty/detect/phantom/report-block flags, gating/key relationships, ALSA jack type/button state, and `struct snd_jack`.
- `struct hda_jack_keymap` maps ALSA jack button type bits to input key codes.
- APIs cover table lookup, clearing/disconnect, dirty marking, detection enable, callback registration, gating, key binding, button state, pin sense, state detection, kctl creation, report sync, unsolicited events, and polling.
- Inline wrappers provide non-MST default versions for device ID 0.

## Control flow
Codec drivers create jack table entries and optionally callbacks with detection-enable helpers, add ALSA jack controls with kctl helpers, and later call report sync after initialization or resume. Hardware unsolicited responses are routed to `snd_hda_jack_unsol_event()`, while polling users call `snd_hda_jack_poll_all()`. Dirty flags ensure pin sense is refreshed only when needed.

## Dependencies
The header depends on Linux error helpers, ALSA jack support, and HDA codec types. It forward-declares `struct auto_pin_cfg`, which connects it to auto-parser output without including the parser header.

## Integration points
- `jack.c` implements the declarations.
- `codec.c` calls dirty marking, polling, report sync, table cleanup, and delayed jack polling during PM and cleanup.
- Codec patch drivers use the callback and keymap APIs for headset buttons, gated jacks, phantom jacks, and DP-MST jack state.

## Risks
- DP-MST handling requires correct `dev_id`; default inline wrappers always use device 0.
- Gating and key-report relationships can recursively affect reported state, so table consistency matters.
- Callbacks receive mutable shared table state through `cb->jack` and `unsol_res`; callback users must not assume stale-free lifetime after table clear.
- Phantom jacks always report presence and bypass normal detection logic.

## Test/build signals
- Build signal is compatibility with `jack.c` and codec drivers.
- Runtime signals include correct ALSA jack controls, unsolicited event handling, polling updates, headset button reports, DP-MST device-specific state, and clean jack removal on codec unbind.
