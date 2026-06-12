# Research: sources/linux/sound/isa/sscape.c

## Purpose
This file implements the low-level ALSA driver for ENSONIQ SoundScape cards, including legacy ISA and ISA PnP variants. It detects ODIE/OPUS hardware, configures board routing, uploads MIDI firmware, creates the AD1845/WSS PCM path, creates an MPU-401 MIDI interface, and provides a MIDI volume mixer control.

## Important APIs/data structures
- `struct soundscape` stores board resources, IRQ/DMA choices, card type, IC type, WSS chip, MIDI state, joystick flag, and lock.
- Firmware blobs are `scope.cod` and `sndscape.co0` through `sndscape.co4`.
- Register helpers access ODIE/OPUS global registers and host-mode data/control ports.
- Major routines include `create_sscape()`, `detect_sscape()`, `sscape_configure_board()`, `create_ad1845()`, `sscape_upload_bootblock()`, and `sscape_upload_microcode()`.

## Control flow
Legacy ISA probing requires explicit IO, IRQ, MPU IRQ, and DMA. PnP probing activates the PnP logical device, extracts resources, identifies VIVO versus SoundScape PnP, and reuses common card creation. `create_sscape()` reserves resources, requests DMA, detects the board through host/ODIE checks, configures IRQ/DMA/codec routing, creates the WSS codec, and for non-VIVO cards uploads a bootblock to discover the microcode version, uploads the selected firmware, creates MPU-401, and restores MIDI state. Suspend saves WSS state; resume reconfigures board registers and reloads MIDI firmware if it had been enabled.

## Dependencies
The file depends on ALSA WSS, MPU-401 UART, firmware loading, ISA and PnP infrastructure, ISA DMA helpers, Linux I/O port access, spinlocks, and delay/sleep timing. It uses AD1845-specific WSS register programming for non-VIVO boards.

## Integration points
ISA registration uses `snd_sscape_driver`; PnP registration uses `sscape_pnpc_driver`. The MPU-401 open callbacks call `verify_mpu401()` to refuse MIDI access unless firmware is active. The WSS chip is the PCM/mixer/timer endpoint, while the SoundScape host interface controls firmware and MIDI state.

## Risks
Firmware upload is DMA-based and timing-sensitive, with long waits for on-board processor and host acknowledgements. The file contains many magic values inherited from older driver knowledge, increasing regression risk around board variants. MIDI open is deliberately guarded because using MPU-401 before firmware is loaded may hang hardware. PnP and non-PnP paths differ in WSS port and DMA2 handling.

## Test/build signals
Runtime signals include detected card type logs, successful AD1845/WSS PCM and mixer creation, optional timer creation, successful `scope.cod` and `sndscape.coN` firmware upload, working MPU-401 only after firmware verification, and MIDI volume control behavior. Build signals include `CONFIG_PNP` and `CONFIG_PM` gated paths plus firmware declarations.
