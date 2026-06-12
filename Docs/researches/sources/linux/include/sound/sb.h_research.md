# Research: sources/linux/include/sound/sb.h

## Purpose
This header defines the ALSA Sound Blaster DSP abstraction, including hardware variants, DSP command/register constants, mixer register constants, PCM/MIDI state, interrupt helpers, mixer-control helpers, and creation/configuration APIs.

## Important APIs/Data Structures
`enum sb_hw_type` lists SB and compatible variants. `struct snd_sb` stores DSP port/resource, MPU port, IRQ, DMA channels, version, hardware type, ALS4000 extras, open/mode/rate state, DMA sizing, mixer lock, card/PCM/rawmidi links, substreams, locks, proc entry, and PM register save area. Macros define DSP I/O offsets, DSP commands, MIDI commands, SB2/SBPro/SB16/DT019x/ALS4000 mixer registers, IRQ/DMA setup bits, and mixer-control value packing. APIs include DSP command/read/reset/create, mixer read/write/new/suspend/resume, SB8/SB16 PCM and MIDI helpers, interrupt handlers, and `snd_sbmixer_add_ctl`.

## Control Flow
A legacy driver creates the DSP object with ports, IRQ, and DMA channels, resets the DSP, creates mixer controls, initializes PCM and MIDI devices, and handles interrupts for PCM or MIDI. PCM open/trigger paths program DSP commands and DMA mode; mixer callbacks read/write indexed mixer registers.

## Dependencies
The header includes ALSA PCM and rawmidi headers plus Linux interrupt and I/O helpers. PM-specific mixer save/restore is gated by `CONFIG_PM`.

## Integration Points
Sound Blaster ISA/PCI compatible drivers use this header to share common DSP, mixer, PCM, and rawmidi logic. `sb16_csp.h` builds on `struct snd_sb` for CSP support.

## Risks
Hardware variants differ in command sets, DMA width, mixer registers, IRQ status bits, and MPU behavior. Incorrect locking around DSP ports or mixer registers can race interrupts. ISA DMA size limits and rate locks matter for duplex operation. PM save/restore must match mixer register layout.

## Test/Build Signals
Build signals are SB8/SB16-compatible drivers and PM combinations. Runtime signals include DSP reset/version detection, PCM playback/capture via 8-bit and 16-bit DMA, MIDI operation, mixer control behavior, IRQ acknowledgement, and resume restoring mixer state.
