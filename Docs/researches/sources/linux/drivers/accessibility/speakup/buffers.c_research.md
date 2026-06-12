# Research: sources/linux/drivers/accessibility/speakup/buffers.c

## Purpose
This file owns Speakup's speech output ring buffer and the TTY throttling helpers that keep console producers from outrunning the synthesizer. It is a core flow-control layer between screen-reading logic and the active synth backend.

## Important APIs/Data Structures
- Static ring buffer state:
  - `synth_buffer[SYNTH_BUF_SIZE]`
  - producer/consumer pointers `buff_in`, `buff_out`
  - `buffer_end`
- Exported APIs:
  - `speakup_start_ttys()`
  - `synth_buffer_empty()`
  - `synth_buffer_add(u16 ch)`
  - `synth_buffer_getc()`
  - `synth_buffer_peek()`
  - `synth_buffer_skip_nonlatin1()`
  - `synth_buffer_clear()`
- Internal helpers:
  - `speakup_stop_ttys()`
  - `synth_buffer_free()`

## Control Flow
- Writers call `synth_buffer_add()` for each character destined for speech.
- If no synth is alive, `synth_buffer_add()` exits early to avoid stopping TTYs with no consumer available to restart them.
- When free space drops below a threshold, `synth_buffer_add()` nudges `synth_start()` and stops all console TTYs via `speakup_stop_ttys()`.
- Consumers drain the ring with `synth_buffer_getc()` or inspect the next element with `synth_buffer_peek()`.
- Once the synth catches up, `speakup_start_ttys()` walks all consoles and restarts any TTYs that had been flow-controlled.
- `synth_buffer_skip_nonlatin1()` advances the consumer pointer past non-Latin-1 entries, supporting synths that cannot emit wider characters.

## Dependencies
- Console and TTY globals such as `MAX_NR_CONSOLES`, `vc_cons`, and `start_tty`/`stop_tty`.
- Global Speakup state from `speakup.h` and `spk_priv.h`, especially `synth`, `synth_start()`, `spk_paused`, and `speakup_console`.
- Uses `u16` because the speech path can carry more than plain 8-bit bytes.

## Integration Points
- `devsynth.c` feeds UTF-8-decoded data into this buffer.
- Synth backend and thread code consume from this ring and are expected to call `speakup_start_ttys()` from safe context after backpressure is relieved.
- The buffer is part of the central Speakup core object listed in the Speakup Makefile, so many other core files can rely on these exported helpers.

## Risks
- The ring buffer state is plain static pointer state with no locking in this file; correct synchronization depends on callers taking the appropriate higher-level locks.
- When the buffer is nearly full, new characters can be silently dropped once free space reaches one slot, favoring liveness over completeness.
- TTY stop/restart logic spans notifier and thread contexts; if the restart path fails to run, user consoles could remain throttled.

## Test/Build Signals
- Multiple functions are `EXPORT_SYMBOL_GPL`, signaling intended cross-file reuse inside the Speakup subsystem and possibly its backend modules.
- The fixed `SYNTH_BUF_SIZE` of 8192 is the key sizing/build constant.
- Build inclusion through `speakup-y` marks this file as mandatory core infrastructure for any enabled Speakup configuration.
