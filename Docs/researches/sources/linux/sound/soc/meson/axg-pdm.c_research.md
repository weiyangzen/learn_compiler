# Research: sources/linux/sound/soc/meson/axg-pdm.c

## Purpose
This file implements the AXG PDM microphone input DAI. It configures PDM clocks, channel enable/reset masks, sample pointer timing, HCIC/LPF/HPF decimation filters, capture sample format, and trigger-time enable/disable for the PDM hardware block.

## Important APIs and Data Structures
Filter configuration is represented by `struct axg_pdm_hcic`, `struct axg_pdm_lpf`, `struct axg_pdm_hpf`, `struct axg_pdm_filters`, and `struct axg_pdm_cfg`. `struct axg_pdm` stores match config, regmap, and clocks `dclk`, `sysclk`, and `pclk`.

Important functions include `axg_pdm_probe()`, `axg_pdm_dai_probe()`, `axg_pdm_dai_remove()`, `axg_pdm_startup()`, `axg_pdm_shutdown()`, `axg_pdm_hw_params()`, `axg_pdm_trigger()`, `axg_pdm_set_lpf_filters()`, and clock/sample-pointer helpers. The DAI advertises capture-only 1-8 channels, continuous rates up to 48 kHz, and `S24_LE`/`S32_LE`.

## Control Flow
Probe allocates state, reads match config, maps registers, initializes regmap, obtains pclk/dclk/sysclk, and registers one component/DAI. DAI probe enables pclk, sets/enables sysclk so registers are accessible, disables the block and filter bypass, programs HCIC/HPF controls, and writes LPF coefficients. Startup enables dclk and all filters. `hw_params` selects 24-bit or 32-bit output mode, sets sysclk and dclk from sample rate and oversampling factor, programs the sample pointer at 75% of the PDM half-period, and enables the requested number of channels. Trigger toggles PDM enable. Shutdown disables filters and dclk; DAI remove disables sysclk and pclk.

## Dependencies
The file depends on platform/OF APIs, regmap MMIO, clock APIs, ASoC DAI APIs, PCM parameter helpers, and static default filter coefficient tables embedded in the file.

## Integration Points
The platform driver matches `amlogic,axg-pdm`. AXG sound-card Kconfig implies this driver, and machine links can use the `PDM` capture DAI with downstream DMIC-style capture paths.

## Risks
Filter coefficients are fixed defaults with a TODO for firmware/configurable alternatives, so microphone-specific tuning is limited. Register access requires sysclk and pclk; disabling clocks too early can cause bus errors. Sample pointer calculation warns and fails if sysclk is too fast relative to dclk. Only 24- and 32-bit sample widths are supported.

## Test and Build Signals
Build signals include `SND_MESON_AXG_PDM` compilation. Runtime signals include successful clock acquisition, DAI probe loading all filter taps without exceeding `PDM_LPF_MAX_STAGE`, capture `hw_params` setting dclk to `rate * oversampling`, correct channel masks for 1-8 channels, and clean enable/disable on trigger/startup/shutdown.
