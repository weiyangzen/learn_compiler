# Research: sources/linux/sound/soc/pxa/pxa2xx-i2s.c

## Purpose
This file implements the PXA2xx I2S ASoC DAI and component. It programs the serial audio registers, assigns stereo DMA data, controls the I2S clock, supports I2S/left-justified mode and basic master/slave settings, and delegates PCM operations to the PXA2xx PCM library.

## Important APIs/data structures
Register definitions cover `SACR0`, `SACR1`, `SASR0`, `SAIMR`, `SAICR`, `SADIV`, and `SADR`. `struct pxa_i2s_port` caches suspend state, master flag, and format. Static DMA data uses channel names `tx` and `rx`. DAI ops include probe/remove, startup/shutdown, trigger, hw_params, set_fmt, and set_sysclk.

## Control flow
Platform probe maps MMIO, fills DMA FIFO addresses, and registers the component/DAI. DAI probe gets `I2SCLK`, resets the controller, disables replay/record, masks FIFO service interrupts, and initializes DMA data. `hw_params` enables the clock, assigns DMA data, configures thresholds/format if inactive, enables service interrupts per direction, and writes a hard-coded divider for supported sample rates. Trigger starts playback/capture by clearing disable bits and enabling the link. Shutdown disables the direction and turns off the link/clock when both directions are disabled.

## Dependencies
Dependencies include PXA2xx PCM library callbacks, ASoC, clock framework, MMIO, platform resources, and local `pxa2xx-i2s.h`.

## Integration points
The platform-driver name and module alias are `pxa2xx-i2s`. The Spitz machine driver references CPU DAI `pxa2xx-i2s` and platform `pxa-pcm-audio`.

## Risks
The condition `if (!(SACR0 & SACR0_ENB))` checks the constant offset rather than the register value, which is a source-level risk in this snapshot. `set_dai_fmt()` does not reject unsupported format/provider combinations explicitly in all cases. Divider programming is table-like and limited to specific rates.

## Test/build signals
Build requires PXA2xx PCM helpers. Runtime validation should cover 8/11.025/16/22.05/44.1/48/96 kHz, I2S and left-justified mode, simultaneous direction shutdown logic, suspend/resume register restore, and DMA FIFO address setup.
