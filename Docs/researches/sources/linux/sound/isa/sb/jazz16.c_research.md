# Research: sources/linux/sound/isa/sb/jazz16.c

## Purpose
`jazz16.c` is the ALSA ISA driver for Media Vision Jazz16 based sound cards. It detects Jazz16 hardware through Sound Blaster DSP commands, configures ports, IRQ, and DMA, creates SB8-compatible PCM/mixer devices, optional OPL3 and MPU-401 devices, and handles basic power management.

## Important APIs/Data Structures
`struct snd_card_jazz16` stores the `struct snd_sb *chip`. Important functions include `jazz16_configure_ports()`, `jazz16_detect_board()`, `jazz16_configure_board()`, ISA match/probe callbacks, suspend/resume callbacks, and the `jazz16_interrupt()` wrapper around `snd_sb8dsp_interrupt()`. Module parameters cover card index/id/enable, SB port, MPU port, IRQs, and 8/16-bit DMA channels.

## Control Flow
ISA match validates explicit port and optional DMA/MPU parameters. Probe allocates an ALSA card, auto-finds IRQ and DMA values when requested, normalizes missing MPU port to zero, detects the board by waking/configuring candidate port indices and issuing Jazz16 DSP identification commands, creates an SB DSP instance, configures DMA/interrupt routing via Jazz16 DSP commands, names the card, creates SB8 DSP PCM and SB mixer, probes OPL3, optionally creates MPU-401 UART, registers the card, and stores driver data.

## Dependencies
The driver depends on Linux ISA/I/O/delay/DMA helper APIs and ALSA SB DSP, SB mixer, OPL3, MPU-401, core, and initval APIs. It reuses SB8 DSP interrupt and PCM support rather than implementing PCM directly.

## Integration Points
The `sound/isa/sb/Makefile` builds this file as `snd-jazz16` under `CONFIG_SND_JAZZ16`. Runtime integration is through `snd_sbdsp_create()`, `snd_sb8dsp_pcm()`, `snd_sbmixer_new()`, `snd_opl3_create()`, `snd_opl3_hwdep_new()`, and `snd_mpu401_uart_new()`.

## Risks
The captured source shows suspicious uses of original module parameters after auto-detecting local `xirq`, `xdma8`, and `xdma16`; if unchanged, `snd_sbdsp_create()` and board configuration may receive auto sentinel values rather than selected values. There is also a duplicated `xmpu_port = 0` line. Detection temporarily claims the SB I/O range and config port `0x201`, so conflicts fail early. Jazz16 IRQ/DMA bit tables reject unsupported values.

## Test/Build Signals
Build signal is successful `snd-jazz16` module compilation. Runtime signals include Jazz16 revision/model debug output, successful SB DSP creation, PCM and mixer registration, optional OPL3/MPU probe results, and suspend/resume restoring SB mixer state after DSP reset.
