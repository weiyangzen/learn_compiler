# Research: sources/linux/sound/soc/starfive/jh7110_pwmdac.c

## Purpose
`jh7110_pwmdac.c` implements the StarFive JH7110 PWM-DAC ASoC DAI. It exposes a playback-only PCM interface, programs PWM-DAC control fields based on sample rate and channel count, and registers generic DMAengine PCM support.

## Important APIs/Data Structures
- `struct jh7110_pwmdac_dev` stores MMIO base, physical base, current PWM-DAC config, APB/core clocks, APB reset, DMA playback data, and saved control register.
- `struct jh7110_pwmdac_cfg` captures shift, duty cycle, sample count, data-change, data-mode, and data-shift settings.
- DAI ops are `jh7110_pwmdac_dai_probe()`, `jh7110_pwmdac_startup()`, `jh7110_pwmdac_hw_params()`, and `jh7110_pwmdac_trigger()`.
- Runtime/system PM callbacks enable clocks and reset, and save/restore `JH7110_PWMDAC_CTRL`.

## Control Flow
Probe maps registers, obtains `apb` and `core` clocks plus reset, initializes default PWM-DAC parameters and DMA target address, registers the component/DAI, registers DMAengine PCM, and enables runtime PM. During `hw_params`, the driver maps supported rates to `cnt_n` and core-clock rates, sets DMA bus width for mono or stereo, writes PWM-DAC configuration, and programs the core clock. Trigger start/resume/pause-release reprograms and enables the block; stop/suspend/pause disables it.

## Dependencies
The driver depends on common clock, reset, runtime PM, ASoC DAI/component APIs, DMAengine PCM, and a device tree node compatible with `starfive,jh7110-pwmdac`. It expects memory, `apb`/`core` clocks, reset, and DMA resources to be supplied by platform data/device tree.

## Integration Points
The DAI is named `jh7110-pwmdac`, playback supports one or two channels, 8 kHz to 48 kHz, and S16_LE. `snd_soc_dai_init_dma_data()` provides the FIFO write-data register address to the generic DMAengine PCM layer. Machine drivers connect this CPU DAI to a codec or dummy codec as appropriate for PWM-DAC output.

## Risks
Only a fixed set of rates is accepted, and clock rates are hard-coded per rate with a small positive adjustment to compensate for rounding down. Stereo changes DMA width to 4 bytes, so DMA controller and FIFO packing must match. Runtime PM fallback calls resume manually when runtime PM is disabled, making clock/reset state sensitive to probe error paths.

## Test/Build Signals
Build with `CONFIG_SND_SOC_JH7110_PWMDAC`. Runtime signals include probe for `starfive,jh7110-pwmdac`, successful clock/reset acquisition, DMAengine PCM registration, playback at each supported rate, correct mono/stereo DMA width, suspend/resume restoring `CTRL`, and trigger stop ordering via `SND_SOC_TRIGGER_ORDER_LDC`.
