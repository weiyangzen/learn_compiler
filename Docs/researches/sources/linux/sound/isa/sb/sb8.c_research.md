# Research: sources/linux/sound/isa/sb/sb8.c

## Purpose
This is the card-level ALSA ISA driver for Sound Blaster 1.0, 2.0, Pro, and compatible 8-bit DSP cards. It handles module parameters, legacy port probing, card creation, PCM/MIDI/mixer/OPL3 setup, suspend/resume, and ISA driver registration.

## Important APIs/data structures
- `struct snd_sb8` stores an FM resource reservation and the shared `struct snd_sb *chip`.
- Module parameters are `index`, `id`, `enable`, `port`, `irq`, and `dma8`.
- `snd_sb8_interrupt()` dispatches the shared IRQ to either PCM handling or SB8 MIDI handling based on `chip->open`.
- `snd_sb8_probe()` is the main probe routine and calls `snd_sbdsp_create()`, `snd_sb8dsp_pcm()`, `snd_sbmixer_new()`, OPL3 setup, and `snd_sb8dsp_midi()`.

## Control flow
The ISA match function requires an enabled slot plus explicit IRQ and DMA values. Probe creates the ALSA card, reserves the standard FM region, probes a fixed or auto-scanned SB base port, rejects SB16-class hardware with a warning, creates PCM and mixer devices, probes OPL3 at hardware-specific offsets, creates the SB8 rawmidi interface, fills card names, and registers the card.

## Dependencies
The file depends on `sb_common.c` for DSP creation, `sb8_main.c` for PCM/interrupt support, `sb8_midi.c` for rawmidi support, `sb_mixer.c` for mixer controls, OPL3 helpers, ALSA core, and ISA bus support.

## Integration points
`module_isa_driver(snd_sb8_driver, SNDRV_CARDS)` is the module entry point. The IRQ handler integrates PCM and MIDI paths by inspecting `SB_OPEN_PCM`. Suspend/resume reuses common DSP reset and mixer save/restore behavior.

## Risks
There is no PnP path; users must supply valid IRQ/DMA parameters. Auto port probing scans only three legacy bases. The shared IRQ dispatch assumes only PCM or MIDI owns the hardware at a time, which matches SB8 half-duplex constraints. OPL3 failures are non-fatal, so a partially functional card can still register.

## Test/build signals
Runtime success is an ALSA card named `SB8` or `SB Pro`, an `SB8 DSP` PCM, an `SB8 MIDI` rawmidi device, optional OPL3 hwdep creation, and correct warnings when SB16 or ALS100-class hardware is found at the selected port.
