# Research: sources/linux/sound/isa/gus/gusextreme.c

## Purpose

`gusextreme.c` drives the Gravis UltraSound Extreme, a combined ES1688 codec and GF1 synth card. It configures both chips, enables GF1 access through ES1688-specific routing, and registers codec PCM/mixer plus optional GF1 synth PCM, mixer, OPL3, and MPU-401 devices.

## Important APIs/Data Structures

- `struct snd_gusextreme` embeds an `snd_es1688` codec state and a pointer to `struct snd_gus_card`.
- Module parameters configure ES1688 port/IRQ/DMA, GF1 port/IRQ/DMA, MPU settings, joystick DAC, channels, and PCM channels.
- Helpers include `snd_gusextreme_es1688_create()`, `snd_gusextreme_gus_card_create()`, `snd_gusextreme_enable_gf1()`, `snd_gusextreme_detect()`, and `snd_gusextreme_mixer()`.
- ISA callbacks provide match/probe and optional PM suspend/resume.

## Control Flow

Probe creates an ALSA card with combined private data, normalizes MPU settings, creates the ES1688 codec with optional auto resource selection, derives the GF1 port from the ES1688 port if unspecified, creates the shared GUS card, and enables GF1 access by writing ES1688 mixer/init registers. It then probes GF1 reset state, initializes shared GUS code, verifies that the card is ESS/GUS Extreme, creates ES1688 PCM and mixer, optionally creates GF1 PCM, creates GF1 mixer, renames mixer controls to synth-oriented names, adds OPL3 if present, adds MPU-401 if configured, and registers the card.

## Dependencies

- Uses shared GUS APIs and ES1688 codec APIs from `<sound/es1688.h>`.
- Uses ALSA MPU-401 and OPL3 helpers.
- Relies on legacy ISA auto-probe helpers and direct I/O programming.

## Integration Points

- The ES1688 codec provides normal PCM/mixer while GF1 provides synth PCM and mixer controls.
- OPL3 and MPU-401 attach through ES1688 port state.
- PM resume resets ES1688, re-enables GF1 routing, then resumes shared GUS state.

## Risks

- `snd_gusextreme_enable_gf1()` is reverse-engineered and port-bit sensitive; changing the sequence can make GF1 inaccessible.
- Resource selection spans two chips with separate IRQ/DMA sets, increasing conflict risk.
- Mixer rename paths depend on exact ES1688 control names.
- Probe expects `gus->ess_flag`; shared feature detection regressions can reject the card.

## Test/Build Signals

- Build `CONFIG_SND_GUSEXTREME`.
- Probe should expose ES1688 codec PCM as device 0 and optional GF1 synth PCM as device 1.
- Test ES1688 playback/capture, GF1 synth playback, mixer renames, OPL3 detection, MPU-401, and suspend/resume.
