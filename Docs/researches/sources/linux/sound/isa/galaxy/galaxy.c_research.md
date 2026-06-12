# Research: sources/linux/sound/isa/galaxy/galaxy.c

## Purpose

`galaxy.c` is the shared ALSA ISA driver body for Aztech AZT1605 and AZT2316 Sound Galaxy cards. It detects the SB-compatible DSP front end, programs the card configuration latch, switches the hardware into WSS mode, and registers ALSA WSS PCM/mixer/timer plus optional MPU-401 and OPL3 devices.

## Important APIs/Data Structures

- `struct snd_galaxy` stores mapped SB, config, and WSS ports, the saved hardware config value, and requested I/O resources.
- DSP helpers `dsp_reset()`, `dsp_command()`, `dsp_get_byte()`, and `dsp_get_version()` implement SB-style command handshakes.
- WSS helpers `wss_detect()` and `wss_set_config()` validate and program the WSS config register.
- `snd_galaxy_match()` validates module parameters and builds `config[]` and `wss_config[]`.
- `galaxy_init()`, `galaxy_config()`, `galaxy_wss_config()`, and `__snd_galaxy_probe()` perform hardware detection and ALSA device creation.

## Control Flow

Module parameters provide SB port, WSS port, IRQ, playback/capture DMA, optional MPU port/IRQ, and optional FM port. `snd_galaxy_match()` rejects auto or unsupported mandatory resources, encodes valid resource choices into chip-specific `GALAXY_CONFIG_*` bits, and enables game-port routing.

Probe allocates an ALSA card with `struct snd_galaxy` as private data, requests/maps the SB port, resets the DSP, checks the wrapper-specified DSP version, reads the card type, requests/maps the config port, saves and updates the config latch, requests/maps the WSS port, validates the WSS signature, programs WSS IRQ/DMA config, and switches the card to WSS mode. It then creates WSS PCM, mixer, and timer devices and optionally registers MPU-401 and OPL3 devices before `snd_card_register()`.

Card free disables the WSS config and restores the saved Sound Galaxy config latch.

## Dependencies

- Wrapper files must define card names, DSP version, config size, and `GALAXY_CONFIG_*` bit fields.
- Uses Linux ISA driver APIs, devm resource management, I/O port mapping, delays, and CPU relax loops.
- Uses ALSA WSS, MPU-401 UART, OPL3, core card, and initval interfaces.

## Integration Points

- Instantiated by `azt1605.c` and `azt2316.c`; it is not built as an independent source object.
- Registers an ISA driver through `module_isa_driver()`.
- Integrates with ALSA WSS by calling `snd_wss_create()`, `snd_wss_pcm()`, `snd_wss_mixer()`, and `snd_wss_timer()`.
- Optional MIDI/FM integration is through `snd_mpu401_uart_new()`, `snd_opl3_create()`, `snd_opl3_timer_new()`, and `snd_opl3_hwdep_new()`.

## Risks

- Resource validation mutates global module-parameter arrays; failed probing can leave encoded state in `config[]`/`wss_config[]`.
- The config-port protocol toggles a set bit and writes little-endian byte chunks; wrapper config size/layout mistakes directly affect hardware programming.
- WSS and MPU IRQ sharing is rejected, so future changes must preserve that conflict check.
- The AZT1605 and AZT2316 mode-switch quirks differ; common-code cleanup can accidentally apply the wrong reset behavior.
- ISA probing depends on user-specified mandatory resources, so poor error messages or defaults make cards appear missing.

## Test/Build Signals

- Compile both wrapper modules because this source is compiled under two macro environments.
- Probe logs should show Sound Galaxy type and selected SB/WSS ports.
- Negative tests should reject invalid ports, IRQs, capture DMA combinations, and WSS/MPU IRQ sharing.
- Runtime ALSA tests should exercise WSS playback/capture, timer creation, optional MPU polling/IRQ mode, and optional OPL3 detection.
