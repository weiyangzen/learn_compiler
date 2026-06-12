# Research: sources/linux/sound/soc/renesas/ssi.c

## Purpose
This file implements the older SuperH on-chip SSI I2S CPU DAI for SH7760/SH7780. It provides simplex playback or capture over SSI with DMA enable/disable control and configurable format, sample width, channels, and clock divider.

## Important APIs/data structures
`struct ssi_priv` stores hard-coded MMIO base, requested sysclk, and an `inuse` flag per SSI instance. `ssi_cpu_data[]` contains one or two SSI blocks depending on CPU subtype. The main DAI callbacks are `ssi_startup`, `ssi_shutdown`, `ssi_trigger`, `ssi_hw_params`, `ssi_set_sysclk`, `ssi_set_clkdiv`, and `ssi_set_fmt`. `sh4_ssi_dai[]` exposes `ssi-dai.0` and, on SH7760, `ssi-dai.1`.

## Control flow
Startup rejects concurrent use because the hardware has one data line and no full duplex. `hw_params` programs direction, channel count, data word length, and system word length in `SSICR`. `set_fmt` configures I2S/right-justified/left-justified mode, gated clock mode, clock polarity, and clock/frame provider bits. `set_clkdiv` writes the SSI bit-clock divider. Trigger start sets DMA enable and SSI enable; trigger stop clears both. Probe registers the static DAI array and component.

## Dependencies
The driver depends on SuperH CPU subtype configuration, raw MMIO access, platform-device registration, and ASoC DAI/component APIs. It assumes board code has already configured the pinmux for SSI output pins and provided suitable external clocking at `HAC_BIT_CLK`.

## Integration points
The platform driver name is `sh4-ssi-dai`, component name is `sh4-ssi`, and DAIs are named `ssi-dai.0`/`ssi-dai.1`. Companion PCM/DMA platform support is expected outside this file. Machine drivers configure sysclk, divider, and DAI format through standard ASoC operations.

## Risks
MMIO addresses are hard-coded by CPU subtype, and `SSIREG` dereferences them directly. The simplex `inuse` guard has a FIXME about locking, so simultaneous opens could race. Several switch statements use intentional fallthrough style without explicit annotations. Unsupported channel counts or computed system word lengths fail at `hw_params`.

## Test/build signals
Build requires `CONFIG_CPU_SUBTYPE_SH7760` or `CONFIG_CPU_SUBTYPE_SH7780`; other subtypes hit a preprocessor error. Runtime validation should exercise each supported format/rate/channel combination, confirm DMA starts/stops with `SSICR` updates, and verify no concurrent playback/capture open succeeds.
