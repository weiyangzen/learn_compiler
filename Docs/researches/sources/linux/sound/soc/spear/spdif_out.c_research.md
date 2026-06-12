# Research: sources/linux/sound/soc/spear/spdif_out.c

## Purpose
This file implements the SPEAr SPDIF output ASoC DAI for playback streams.

## Important APIs/Data Structures
`struct spdif_out_dev` stores clock, SPEAr DMA data, saved rate/core frequency/mute state, running flag, MMIO base, DMAengine playback metadata, and PCM config. The DAI supports stereo S16_LE playback at common SPDIF rates from 32 kHz to 192 kHz. It exposes `IEC958 Playback Switch`.

## Control Flow
Probe allocates state, maps registers, gets the clock, reads platform data, fills DMA parameters, registers component/DAI, and registers SPEAr DMAengine PCM. Startup enables the clock, marks running, and resets/configures hardware. `hw_params` chooses a core clock family based on sample rate and programs the SPDIF divider. Trigger switches output mode between audio data, muted PCM, and off. Mute updates saved state and hardware opmode. PM suspend disables the clock when running; resume reenables clock and restores configuration/rate.

## Dependencies
It depends on platform data, clocks, MMIO, ASoC, DMAengine PCM, SPEAr DMA, and local SPDIF register definitions.

## Integration Points
The platform driver name is `spdif-out`, with module alias `platform:spdif_out`. It uses the local SPEAr PCM helper and platform DMA filter.

## Risks
Probe dereferences platform data without a null check. Clock setup ignores `clk_set_rate` failure inside `spdif_out_clock`. Supported DAI rates omit some rates handled in the switch.

## Test/Build Signals
Build with `CONFIG_SND_SPEAR_SPDIF_OUT` and PCM helper. Runtime tests should cover playback start/stop, mute control while running and stopped, PM suspend/resume, and sample-rate divider programming.
