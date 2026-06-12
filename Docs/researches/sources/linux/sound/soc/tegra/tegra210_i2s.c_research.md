# Research: sources/linux/sound/soc/tegra/tegra210_i2s.c

## Purpose
This file implements the Tegra210/Tegra264 I2S ASoC driver. It manages the AHUB-facing CIF ports and external DAP ports, configures frame format, master/slave mode, clocking, TDM slots, FIFO threshold, loopback, CIF conversion, and stream reset sequencing.

## Important APIs/Data Structures
- `struct tegra210_i2s`: runtime state for clocks, regmap, client conversion overrides, CIF conversions, DAI format, fsync width, BCLK ratio, slot masks, FIFO threshold, and loopback.
- `struct tegra_i2s_soc_data`: SoC-specific regmap, component driver, channel maximum, shifted TX/control offsets, FSYNC width field, and slot mask.
- `tegra210_i2s_set_fmt`: handles clock provider mode, I2S/DSP/left/right-justified formats, LRCK polarity, edge selection, and data offset.
- `tegra210_i2s_hw_params`: programs CIF audio/client formats, sample size, FIFO threshold, CIF direction, and timing parameters.
- `tegra210_i2s_set_timing_params`: computes BCLK rate and channel bit count, sets clocks, and programs timing/slot registers.
- `tegra210_i2s_init` and `tegra210_i2s_sw_reset`: DAPM pre-power reset path that waits for inactive status, resets the stream side, and restores control/CIF state.
- Mixer controls for loopback, FSYNC width, playback/capture mono/stereo conversion, playback FIFO threshold, and BCLK ratio.
- `tegra210_parse_client_convert`: reads optional graph endpoint conversion settings from the CIF port.

## Control Flow
Probe selects SoC data, initializes default FIFO threshold, slot masks, loopback, and client format state, obtains the I2S bit clock and optional sync-input clock, maps registers, initializes regmap, parses optional `convert-*` graph data, enables regcache-only mode, updates static DAI channel maxima for the SoC, registers the component/DAIs, and enables runtime PM.

Format setup writes master/slave, frame format, LR polarity, edge control, and data offset. `hw_params` maps PCM audio bits into AHUB CIF fields, applies optional client channel/sample-format conversion from DT, programs I2S sample size, selects RX CIF for playback or TX CIF for capture, applies conversion controls, and programs Tegra210 or Tegra264 CIF. It then computes BCLK and timing, including right-justified data offset and TDM slot masks in FSYNC mode.

DAPM pre-PMU init waits until the selected stream direction is inactive, performs a soft reset, polls completion, and restores saved CIF/stream/global I2S control registers. Runtime resume enables the I2S clock and syncs regcache; suspend marks regcache dirty and disables the clock.

## Dependencies
- ALSA SoC DAI, DAPM, component, controls, and simple-card utility conversion parsing.
- Linux OF graph parsing for optional CIF endpoint conversion settings.
- Linux clock framework, runtime PM, and regmap.
- Tegra CIF helpers `tegra_set_cif` and `tegra264_set_cif`.
- Register definitions from `tegra210_i2s.h`.

## Integration Points
- Registers platform driver `tegra210-i2s` for `nvidia,tegra210-i2s` and `nvidia,tegra264-i2s`.
- Exposes `I2S-CIF` and `I2S-DAP` DAIs; AHUB routes connect XBAR to CIF and the external codec-facing DAP side to MIC/SPK widgets.
- Optional `sync_input` clock lets this I2S instance provide a BCLK-derived reference to other AHUB I/O modules.
- Device-tree graph conversion settings can make AHUB CIF audio channels/sample format differ from external I2S client format.

## Risks
- Static DAI channel maxima are modified at probe time, which can be unsafe for mixed SoC instances.
- BCLK calculation depends on channels, sample size, optional BCLK ratio, and master mode; invalid ratios can exceed timing field limits.
- Right-justified mode defers data offset until `hw_params`, so format and params sequencing matters.
- The playback/capture conversion controls appear to have swapped getter names in the control table labels, which should be checked before changing user-visible behavior.
- Reset restores saved register values after soft reset; missing a direction-specific offset would break Tegra264 layout.
- Optional graph conversion parsing silently leaves defaults if the `ports` or endpoint data is absent.

## Test/Build Signals
- Build validates both Tegra210 and Tegra264 regmap layouts, component drivers, DAI ops, and OF match data.
- Probe should report valid `i2s` clock, optional `sync_input` debug absence only, regmap success, and component registration.
- Runtime tests should cover I2S, DSP_A, DSP_B, left-justified, right-justified, master/slave modes, clock inversion options, TDM slot masks, BCLK ratio, loopback, and suspend/resume.
- Failure signals include invalid frame/clock/inversion format errors, unsupported audio/client formats, clock-rate failures, reset/status timeouts, invalid bit-count errors, and component registration failures.
