# Research: sources/linux/sound/soc/intel/boards/cht_bsw_max98090_ti.c

## Purpose
This Cherrytrail/Braswell machine driver supports MAX98090 codec systems, optionally with a TI TS3A227E headset-detection auxiliary device. It configures SSP2 audio, platform MCLK, jack detection, Chromebook clock quirks, and DAPM routes for headphone, headset mic, internal mic, and speaker.

## Important APIs/Data Structures
- `struct cht_mc_private` stores MCLK, jack state, TS3A227E presence, and quirk flags.
- `QUIRK_PMC_PLT_CLK_0` selects `pmc_plt_clk_0` and keeps it enabled for known Chromebook boards.
- `cht_max98090_headset_dev` is an aux device for `i2c-104C227E:00`.
- `cht_dailink` defines media/deep-buffer FEs and an `SSP2-Codec` BE using `i2c-193C9890:00` / `HiFi`.

## Control Flow
Probe applies DMI clock quirks, detects TS3A227E via ACPI, disables aux-dev use and installs GPIO mappings when the TI chip is absent, fixes platform names, selects MCLK source, enables `pmc_plt_clk_0` permanently for affected boards, applies SOF or legacy card naming, optionally installs PM ops, and registers the card. BE init either registers a notifier for the already-created TS3A227E jack or creates GPIO-backed headphone/mic jack detection, then resets MCLK rate when clock control is active. BE fixup configures CPU SSP2 as 48 kHz stereo S16_LE I2S.

## Dependencies
The driver depends on ACPI, DMI, GPIO, clocks, MAX98090 codec APIs, TS3A227E APIs, ASoC core, and SST Atom controls.

## Integration Points
It integrates with optional TS3A227E as an ASoC aux device. Without TS3A227E, it expects ACPI GPIOs on the parent device for `hp` and `mic`. DMI product-name matches identify Chromebook boards that need the PMC clock-0 behavior.

## Risks
Clock quirk handling is critical: boards using `pmc_plt_clk_0` can lose PLL lock if the clock is disabled. The local source shows likely syntax/build anomalies: a duplicated `clk_disable_unprepare(ctx->mclk);` line after an unbraced `if (!ret)` and a duplicated `{` entry in the DMI table.

## Test/Build Signals
Compile should validate the DMI table and clock-init block syntax. Runtime checks should cover both TS3A227E-present and GPIO-jack paths, permanent clock enable/disable on remove for quirked boards, 48 kHz S16_LE SSP2 fixup, and jack notifier DAPM MICBIAS/SHDN behavior.
