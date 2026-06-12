# Research: sources/linux/sound/isa/gus/gusmax.c

## Purpose

`gusmax.c` is the ALSA ISA driver for Gravis UltraSound MAX cards. It combines a GF1 synth engine with a WSS codec, handles their shared IRQ/DMA routing, and registers codec PCM/mixer/timer plus GF1 synth PCM and raw MIDI.

## Important APIs/Data Structures

- `struct snd_gusmax` stores shared IRQ number, ALSA card, GF1 state, WSS codec state, and status-register ports.
- `snd_gusmax_detect()` probes GF1 reset behavior.
- `snd_gusmax_interrupt()` dispatches a shared IRQ between GF1 and WSS status sources.
- `snd_gusmax_init()` programs MAX control routing and card flags.
- `snd_gusmax_mixer()` renames WSS AUX controls to Synth and CD names.
- ISA callbacks provide match/probe and optional PM hooks.

## Control Flow

Probe auto-selects IRQ/DMA resources if needed, creates a GF1 card with negative IRQ to avoid requesting it in shared core code, detects GF1, saves status ports, programs MAX control bits, and initializes shared GUS services. It verifies `gus->max_flag`, requests the shared IRQ with the MAX combined handler, creates the WSS codec at `port + 0x10c` sharing IRQ and DMA resources, registers WSS PCM/mixer/timer, optionally adds GF1 synth PCM, renames mixer controls, adds GF1 rawmidi, formats the card long name, and registers the card.

## Dependencies

- Uses shared GUS library, ALSA WSS codec helpers, ISA resource helpers, and direct I/O.
- Depends on `snd_wss_interrupt()` and `snd_gus_interrupt()` for sub-dispatch.
- PM support depends on WSS suspend/resume callbacks and shared GUS suspend/resume.

## Integration Points

- Shared IRQ handler loops while either GF1 or WSS status remains pending, with a bounded iteration count.
- WSS codec is the primary PCM device; GF1 synth PCM is added separately when requested.
- Mixer renames align generic WSS AUX controls with GUS MAX board wiring.

## Risks

- Shared IRQ/DMA setup is delicate; GF1 creation with negative IRQ is intentional to prevent duplicate IRQ ownership.
- Combined interrupt loop must clear both devices or it can storm.
- Control-register routing must be restored before resume, or codec/GF1 access can fail.
- Mixer renames depend on default WSS control names and indexes.

## Test/Build Signals

- Build `CONFIG_SND_GUSMAX`.
- Runtime should validate WSS playback/capture, GF1 synth PCM, raw MIDI, and shared interrupt handling.
- Suspend/resume should restore MAX control routing and both WSS/GF1 devices.
- Mixer enumeration should show Synth and CD names after renaming.
