# Research: sources/linux/drivers/accessibility/speakup/speakup_decext.c

## Purpose
- Implements Speakup support for external DECtalk synthesizers, including DECtalk-specific command strings, flow-control status handling, and an escape-aware catch-up loop for punctuation-sensitive speech pacing.
- It is a tty-backed synth module but one with custom receive-state handling and buffered-output rules.

## Important APIs/Data Structures
- Important routines are `read_buff_add()`, `synth_full()`, `do_catch_up()`, and `synth_flush()`, plus the `synth_decext` descriptor and its DECtalk-specific `vars[]` table.
- The driver sets `SF_DEC`, provides a receive callback that updates `last_char`, and uses `spk_ttyio_ops` only for transport rather than for buffered speech logic.

## Control Flow
- Incoming bytes update `last_char`, letting `synth_full()` treat `0x13` as a flow-control/full signal. The catch-up loop peeks buffered characters, skips non-Latin-1, handles flush requests, tracks whether it is inside DECtalk `[...]` escape commands, and sends `PROCSPEECH` on punctuation or time-budget boundaries only when not inside an escape.
- Flushing clears tty buffers, resets `in_escape`, and sends the DECtalk-specific abort string `"\033P;10z\033\\"` instead of a generic clear byte.

## Dependencies
- Depends on the tty transport backend, the core speech buffer and timing variables, and the DECtalk protocol conventions encoded in its command strings and flow-control bytes.
- The escape-aware pacing logic also depends on the core speech layer preserving the DECtalk command syntax verbatim in the buffer.

## Integration Points
- This is one of the DECtalk-family drivers that add custom speech-buffer draining on top of the common transport so that the synth's control language and punctuation timing stay coherent.
- It integrates with the main Speakup punctuation policy through `SF_DEC`, which causes the core character-output logic to treat punctuation differently around spelled words and direct synth output.

## Risks
- The custom `in_escape` state machine is easy to desynchronize if buffers are flushed mid-command or if command delimiters appear unexpectedly, which can lead to stray `PROCSPEECH` injections inside device commands.
- Receive-side fullness detection is also crude, relying on the last observed byte rather than a richer status exchange.

## Test/Build Signals
- Runtime success is that DECtalk external devices stay responsive under buffered speech, flush correctly, and do not speak raw control syntax due to misplaced `PROCSPEECH` bytes.
- Build confidence comes from the driver still matching the tty transport API and from its `SF_DEC` interactions remaining aligned with the core punctuation logic in `main.c`.
