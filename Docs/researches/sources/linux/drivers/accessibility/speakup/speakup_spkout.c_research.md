# Research: sources/linux/drivers/accessibility/speakup/speakup_spkout.c

## Purpose
- Implements Speakup support for Speak Out synthesizers as a mostly data-driven tty-backed module with synth-side indexing and a custom flush sequence.
- Its main specialization is the command vocabulary and the decision to use `send_xchar()` for clearing the synth.

## Important APIs/Data Structures
- The main local piece is `synth_flush()`, supported by the `synth_spkout` descriptor, its `vars[]` table, and the indexing command format `"\x05[%c"`.
- Everything else is delegated to shared helpers such as `spk_ttyio_synth_probe()`, `spk_ttyio_release()`, `spk_ttyio_synth_immediate()`, and `spk_do_catch_up()`.

## Control Flow
- Probe is generic tty probe only; subsequent speech output is handled by the shared catch-up loop and the Speak Out command strings encoded in `vars[]`.
- Flush explicitly drains the tty buffer and sends the clear byte via `send_xchar()`, which is different from synths that use `synth_out()` or a longer escape sequence for reset behavior.

## Dependencies
- Depends on the tty transport backend, the common var/sysfs layer, and the core indexing support via `spk_synth_get_index()`.
- It also depends on the target tty implementation exposing `send_xchar()` semantics that the Speak Out device can use as a clear operation.

## Integration Points
- This file is another example of a thin transport adapter whose real contribution is the device command vocabulary and indexing descriptor.
- It fits into the main Speakup stack through the shared sysfs variable handlers and the generic speech-buffer draining path.

## Risks
- The module parameters reveal a likely maintenance hazard: the `vol` module parameter is wired to `vars[PITCH_ID].u.n.default_val`, which means boot-time volume configuration appears mismapped and deserves extra scrutiny.
- Beyond that, the driver's behavior is only lightly validated locally because most semantics are delegated to common tty infrastructure.

## Test/Build Signals
- Runtime success is a tty-backed `spkout` synth that flushes cleanly and, when supported, returns synth indices to the core.
- Build confidence is mostly that the shared tty/indexing interfaces still match what the driver declares, and that the parameter wiring remains intentional.
