# Research: sources/linux/sound/soc/intel/boards/cht_bsw_rt5672.c

## Purpose
This file is the ASoC machine driver for Cherrytrail/Braswell and Baytrail-CR platforms using the Realtek RT5672/RT5670 codec. It supports both legacy SST and SOF-parented deployments by changing the exposed card and driver names at probe time.

## Important APIs and Data Structures
`struct cht_mc_private` stores the headset jack, resolved I2C codec name, platform MCLK, and whether the board uses SSP0 instead of SSP2. Static DAPM widgets/routes describe headphone, headset mic, internal DMIC, speaker, platform clock, and SSP-specific backend routing. The driver uses `snd_soc_card`, `snd_soc_dai_link`, `snd_soc_ops`, `snd_soc_jack_pin`, `devm_clk_get`, `rt5670_sel_asrc_clk_src`, and RT5670 jack helpers.

## Control Flow
Probe allocates private data, resolves the ACPI codec device name, optionally switches the CPU DAI to `ssp0-port` for Bay Trail CR, fixes platform names, gets `pmc_plt_clk_3`, selects SOF or non-SOF card naming, and registers the card. `cht_codec_init()` adds GPIO mappings, configures ASRC, adds SSP0/SSP2 routes, creates jack controls, and sets MCLK rate. Runtime DAPM events in `platform_clock_control()` enable or disable MCLK and move codec sysclk between PLL and RC clock.

## Dependencies
The file depends on ASoC core, RT5670 codec APIs, Atom SST controls for DPCM link indexes, ACPI machine data, Intel SoC quirk helpers, and the common clock framework. It assumes RT5670-compatible codec DAI naming and the `pmc_plt_clk_3` clock.

## Integration Points
It integrates with platform data from `snd_soc_acpi_mach`, SOF-parent detection through `snd_soc_acpi_sof_parent()`, ASoC suspend/resume hooks for jack handling, and topology-defined FE/BE links. The codec I2C name is rewritten from ACPI HID data so the static DAI link binds to the discovered codec instance.

## Risks
Clock handling is sensitive: failed MCLK setup, wrong SSP selection, or an incorrect sysclk transition can break audio or jack detection. The SSP0 special case depends on `acpi_ipc_irq_index`. The global static card and DAI link structures are mutated at probe, so multi-instance use would be risky. Route choices must stay aligned with topology and board wiring.

## Test and Build Signals
Build coverage requires the Intel Atom/SOF ASoC machine-driver configuration and RT5670 codec support. Runtime signals include successful `devm_snd_soc_register_card()`, stable jack detect across suspend/resume, 48 kHz constrained PCM startup, and valid playback/capture through the SSP0 or SSP2 backend.
