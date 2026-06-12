# Research: sources/linux/sound/isa/gus/gus_io.c

## Purpose

`gus_io.c` is the GF1/InterWave register and DRAM I/O primitive layer. It centralizes 8-bit, 16-bit, address, AdLib-compatible timer, voice-count, and direct DRAM byte access routines used by the rest of the GUS driver library.

## Important APIs/Data Structures

- Public unlocked helpers include `snd_gf1_write8()`, `snd_gf1_look8()`, `snd_gf1_write16()`, `snd_gf1_look16()`, `snd_gf1_write_addr()`, `snd_gf1_read_addr()`, `snd_gf1_ctrl_stop()`, and `snd_gf1_adlib_write()`.
- Interrupt-safe locked variants include `snd_gf1_i_write8()`, `snd_gf1_i_look8()`, `snd_gf1_i_write16()`, `snd_gf1_i_look16()`, and `snd_gf1_i_ctrl_stop()`.
- DRAM helpers include `snd_gf1_dram_addr()`, `snd_gf1_poke()`, and `snd_gf1_peek()`.
- `snd_gf1_delay()` and `snd_gf1_select_active_voices()` implement hardware timing and voice-rate programming.

## Control Flow

Low-level inline helpers select a GF1 register through `reg_regsel`, perform memory barriers, and access the data port. Address helpers translate GF1 voice addresses differently for enhanced InterWave mode and 16-bit samples. Locked wrappers acquire `reg_lock` around those primitives for callers that do not already hold the register lock.

DRAM byte helpers program the GF1 DRAM address registers and access the DRAM data port. `snd_gf1_select_active_voices()` clamps voice count to 14-32, forces 32 voices in enhanced mode, computes playback frequency, and writes the active voice count register for plain GF1.

## Dependencies

- Uses I/O port macros and GF1 register addresses stored in `struct snd_gus_card`.
- Locking depends on `gus->reg_lock` initialized by `snd_gus_create()`.
- Many constants and `GUSP()` come from `<sound/gus.h>`.

## Integration Points

- Nearly every shared GUS subsystem calls this file for hardware access: reset, DMA, PCM, mixer, timer, UART, memory detection, and board drivers.
- Several functions are exported by `gus_main.c` for external synth modules.
- The active voice selection feeds playback-frequency conversion in `gus_volume.c` and PCM pitch setup in `gus_pcm.c`.

## Risks

- Callers must choose locked or unlocked helpers correctly. Calling unlocked helpers without an enclosing lock can interleave register select/data writes.
- Address conversion rules differ between enhanced and legacy GF1 modes; mistakes cause sample playback from wrong memory locations.
- Hardware delays and memory barriers are part of the bus protocol and should not be removed as cosmetic cleanup.
- `snd_gf1_select_active_voices()` changes playback frequency, so it affects frequency translation globally.

## Test/Build Signals

- Build all GUS modules to catch exported-helper signature changes.
- Hardware smoke tests should cover register reads/writes, DRAM poke/peek, and voice-count changes.
- PCM playback pitch errors can signal incorrect active-voice or address conversion logic.
