# Research: sources/linux/drivers/accessibility/speakup/speakup_dectlk.c

## Purpose
- Implements Speakup support for DECtalk Express, adding device indexing support, XON/XOFF-style fullness handling, flush acknowledgements, and voice-default tracking on top of a tty-backed transport.
- It is the richest external DECtalk driver in this subset because it parses inbound control characters and exposes indexing to the core read-all machinery.

## Important APIs/Data Structures
- Important routines are `read_buff_add()`, `get_index()`, `do_catch_up()`, and `synth_flush()`, with the synth descriptor `synth_dectlk` carrying default pitch/volume tables and an `indexing.command` format.
- Important state includes `xoff`, `lastind`, `in_escape`, `is_flushing`, the `flush` wait queue, and the `ap_defaults[]`/`g5_defaults[]` tables used when voices change.

## Control Flow
- Incoming bytes are decoded in `read_buff_add()`: `0x13` and `0x11` toggle the `xoff` backpressure state, `0x01` marks flush completion and wakes waiters, and decimal digits are accumulated into `lastind` so Speakup can correlate synth index callbacks with read-all progress.
- The catch-up loop waits for pending flush completion, drains the core speech buffer with DECtalk-style escape tracking and punctuation-based `PROCSPEECH` insertion, while `synth_flush()` optionally closes an open escape, sets `is_flushing`, flushes the tty buffer, and sends the clear command.

## Dependencies
- Depends on the tty transport, the core buffer/variable APIs, and on DECtalk Express-specific control semantics for flush acknowledgements, indexing, and XON/XOFF flow control.
- It also relies on the core variable layer to reset pitch and volume defaults when `VOICE` changes, using the `default_pitch` and `default_vol` arrays declared in the descriptor.

## Integration Points
- This driver is tightly integrated with Speakup's indexing-aware read-all mode because `get_index()` exposes device-supplied markers that the core uses to sequence sentence playback.
- It also exercises the shared sysfs var plumbing more deeply than most synth modules because the core `spk_var_store()` helper has DECtalk-specific voice-reset behavior that targets this module's default tables.

## Risks
- The interaction between flush acknowledgement waiting, `xoff` flow control, and escape-state management is subtle; getting any of those wrong can deadlock the speech thread or inject malformed DECtalk commands.
- Index parsing is intentionally simple and stateful, so unexpected inbound text can overwrite or lose index values that read-all mode depends on.

## Test/Build Signals
- Expected runtime signals are correct speech output plus functioning index-based read-all behavior, visible flush completion without long stalls, and no persistent `xoff` state.
- Build confidence comes from matching the core indexing API and the tty transport callbacks, since both sides must agree on how indices and flush completion are surfaced.
