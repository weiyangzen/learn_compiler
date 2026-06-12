# Research: sources/linux/sound/isa/gus/gus_reset.c

## Purpose

`gus_reset.c` initializes, resets, stops, suspends, and resumes the GF1 voice engine. It also owns default interrupt handlers and GF1 voice allocation/free logic.

## Important APIs/Data Structures

- `snd_gf1_set_default_handlers()` installs default callbacks for MIDI, timers, voices, and DMA.
- Voice control APIs include `snd_gf1_smart_stop_voice()`, `snd_gf1_stop_voice()`, `snd_gf1_stop_voices()`, `snd_gf1_alloc_voice()`, and `snd_gf1_free_voice()`.
- Hardware lifecycle APIs include `snd_gf1_start()`, `snd_gf1_stop()`, `snd_gf1_suspend()`, and `snd_gf1_resume()`.
- Internal helpers clear GF1 registers, clear voice state, initialize software state, and start hardware.

## Control Flow

Default handlers acknowledge or disable their interrupt source so unexpected events do not keep firing. Startup clears hardware registers, initializes software voice state, selects active voices, sets default handlers, writes reset/control registers, and initializes GF1 voices to a silent default address. Stop and suspend paths disable interrupts, timers, DMA, UART, and active voices.

Voice allocation runs under `voice_alloc`, reserves PCM channels when needed, finds an unused voice, or steals an unused MIDI voice without a client. Free restores default handlers, clears the hardware voice, drops private data, decrements PCM allocation count, and invokes private cleanup if present.

## Dependencies

- Uses GF1 register and voice helpers, delays, interrupt context checks, and DMA helpers.
- Depends on memory allocator state for `default_voice_address`.
- Called from `gus_main.c`, PCM code, MIDI/synth users, and board suspend/resume callbacks.

## Integration Points

- PCM playback allocates GF1 voices here and installs wave/volume handlers.
- IRQ dispatch relies on default handlers being present for unused sources.
- Suspend/resume flows in board drivers call into shared GUS suspend/resume, which uses this reset layer.

## Risks

- Some stop paths sleep for volume ramp-down and are skipped in interrupt context; callers must not assume identical behavior in IRQ and process contexts.
- Voice allocation can reuse MIDI voices without clients, so synth/MIDI ownership flags must be correct.
- Enhanced InterWave mode needs extra accumulator/effect register clearing that plain GF1 does not.
- Clearing handlers before private cleanup can affect callbacks if cleanup expects active handler state.

## Test/Build Signals

- Playback start/stop should not leave stuck voices or repeated voice IRQs.
- Voice allocation stress should respect configured PCM channel limits.
- Suspend/resume should restore usable PCM, MIDI, timers, and default handlers.
- Hardware tests should listen for clicks/pops around voice stop paths, since the code intentionally ramps where possible.
