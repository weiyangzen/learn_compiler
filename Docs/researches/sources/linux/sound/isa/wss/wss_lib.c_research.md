# Research: sources/linux/sound/isa/wss/wss_lib.c

## Purpose
This file is the common ALSA support library for Windows Sound System-compatible codecs, including AD1848/AD1847/AD1845, CS4231/CS4232/CS4236 family devices, InterWave, OPTi 93x, OPL3-SA2 style variants, and CMI8330-like devices. It provides register access, chip detection, mode-change/autocalibration sequencing, DMA-backed PCM playback/capture, timer support, suspend/resume hooks, and standard mixer controls.

## Important APIs and Data Structures
Exported APIs include `snd_wss_out()`, `snd_wss_in()`, `snd_cs4236_ext_out()`, `snd_cs4236_ext_in()`, `snd_wss_mce_up()`, `snd_wss_mce_down()`, `snd_wss_overrange()`, `snd_wss_interrupt()`, `snd_wss_chip_id()`, `snd_wss_create()`, `snd_wss_pcm()`, `snd_wss_timer()`, `snd_wss_info_single()`, `snd_wss_get_single()`, `snd_wss_put_single()`, `snd_wss_info_double()`, `snd_wss_get_double()`, `snd_wss_put_double()`, `snd_wss_mixer()`, and `snd_wss_get_pcm_ops()`.

The central state object is `struct snd_wss` from `<sound/wss.h>`. Important fields used here include the base I/O port, optional control port, IRQ, DMA channels, register image arrays, extended register image, hardware type, single-DMA flag, mode flags, locks, PCM substream pointers, timer pointer, callbacks for DMA sharing and trigger hooks, and optional power-management callbacks. Static tables define supported fixed rates (`rates[]` and `freq_bits[]`), default register images for WSS and OPTi93x, PCM hardware capabilities, timer hardware, TLV scales, and mixer control templates.

## Control Flow
Register access goes through `snd_wss_out()`/`snd_wss_in()`, which wait for codec initialization to finish, select a register with `mce_bit`, access the data register, and maintain the shadow image. MCE transitions are controlled by `snd_wss_mce_up()` and `snd_wss_mce_down()`, with explicit waits for calibration start and completion where required by CS4231-class hardware.

Device creation starts in `snd_wss_create()`: it allocates `struct snd_wss`, reserves I/O ports, requests IRQ/DMA unless shared, handles ThinkPad enablement, probes the chip, initializes registers, installs PM callbacks, and returns the chip pointer. `snd_wss_probe()` first performs AD1848-compatible probing, then identifies CS423x revisions and enhanced CS4236-family IDs, fills register images, writes them to hardware, and applies device-specific mode flags.

PCM flow uses ALSA callbacks. Open clamps hardware capabilities by detected chip and ISA DMA channel, claims DMA, opens the shared codec mode, and assigns substreams. `hw_params` encodes requested rate/format/channels into codec format registers. `prepare` programs ISA DMA and period counters. `trigger` starts or stops playback/capture bits, including grouped trigger synchronization. `pointer` returns the current ISA DMA pointer in frames. Interrupt handling dispatches timer, playback, and capture events, updates overrange counters, and acknowledges codec IRQ status.

Timer flow registers a card timer with codec-specific resolution and starts/stops by programming `CS4231_TIMER_HIGH/LOW` and `CS4231_TIMER_ENABLE`. Mixer flow adds standard WSS controls and implements generic packed-private-value helpers for single and stereo register fields.

## Dependencies
The file depends on Linux ISA I/O, resource management, IRQ handling, ISA DMA helpers from `<asm/dma.h>`, ALSA core/PCM/timer/control APIs, PCM constraints, TLV control definitions, and WSS register/hardware definitions from `<sound/wss.h>`. Power management code is conditional on `CONFIG_PM`.

## Integration Points
Board-specific drivers call `snd_wss_create()` to instantiate the codec, then `snd_wss_pcm()`, `snd_wss_timer()`, and `snd_wss_mixer()` to expose ALSA devices. Some drivers use `snd_wss_get_pcm_ops()` to reuse callbacks with custom PCM construction, or hook `chip->trigger`, `claim_dma`, and `release_dma` for board-specific control. `snd_wss_interrupt()` is the IRQ handler when IRQ is not shared by the parent driver.

## Risks
The file contains many hardware-specific branches, and mistakes in MCE/calibration sequencing can cause timeouts, audible clicks, or broken capture/playback. Single-DMA devices require half-duplex/open-mode enforcement and special interrupt dispatch. Register shadow images must remain synchronized with real hardware, especially across suspend/resume and direct extended register writes. The probe path writes test values to codec registers, so incorrect hardware detection can disturb non-WSS devices at the same port. ISA DMA size limits, 8-bit DMA restrictions, and shared DMA callbacks are common integration hazards.

## Test and Build Signals
Build signals include successful linking of `snd-wss-lib` and dependent drivers resolving exported `snd_wss_*` symbols. Runtime success is indicated by correct chip ID strings, ALSA PCM devices with expected formats/rates, working capture/playback period interrupts, timer interrupts, mixer controls, and suspend/resume recovery. Failure signals include inability to reserve ports/IRQ/DMA, `-ENODEV` from probe, autocalibration timeout logs, broken overrange/interrupt accounting, or missing period elapsed events.
