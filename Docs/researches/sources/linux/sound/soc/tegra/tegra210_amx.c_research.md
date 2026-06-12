# Research: sources/linux/sound/soc/tegra/tegra210_amx.c

## Purpose
This file implements the Tegra AMX ASoC multiplexer. AMX combines/remaps bytes from four input streams into one output stream through hardware map RAM and byte-enable masks, with Tegra210, Tegra194, and Tegra264 variants.

## Important APIs/Data Structures
- `struct tegra210_amx`: runtime state with SoC metadata, map RAM shadow, byte-mask shadow, and regmap.
- `struct tegra210_amx_soc_data`: SoC-specific regmap, auto-disable support, max channels, RAM depth, byte-mask size, offset, and optional extra controls.
- `tegra210_amx_write_map_ram`: writes cached map RAM words and output byte enable masks to hardware.
- `tegra210_amx_startup`: waits for the block to be disabled and performs soft reset before output startup.
- `tegra210_amx_set_audio_cif`: maps PCM params into RX/TX CIF configuration.
- `tegra210_amx_in_hw_params`: programs optional auto-disable frame-period registers and input CIF controls.
- `tegra210_amx_get_byte_map` and `tegra210_amx_put_byte_map`: expose byte remapping controls with 256 as the disabled sentinel.
- Tegra210/Tegra194/Tegra264 regmap access callbacks and defaults.

## Control Flow
Probe maps registers, initializes regmap in cache-only mode, allocates map and byte-mask shadows sized by SoC data, adjusts the output DAI capture channel maximum, registers the component and five DAIs, and enables runtime PM.

The four RX CIF DAIs configure their corresponding input CIF registers and, when `auto_disable` is set, program frame-period timeout registers plus CYA/auto-disable enable. The TX/output DAI startup ensures the AMX is idle and reset. Its `hw_params` programs the output CIF. Runtime resume enables regmap access, syncs cached registers, configures RX dependency to `WAIT_ON_ANY`, and rewrites map RAM and byte masks.

Byte-map controls store values in a byte array view of `amx->map` and toggle the corresponding bit in `amx->byte_mask`. Enabled values are 0..255; value 256 is represented by a cleared mask bit and zero byte value.

## Dependencies
- ALSA SoC component, DAI, DAPM, and mixer-control infrastructure.
- Linux regmap with flat cache and defaults.
- Runtime PM and platform/OF device matching.
- Tegra CIF helpers for normal and Tegra264 CIF programming.
- Register definitions and data structures in `tegra210_amx.h`.

## Integration Points
- Registers platform driver `tegra210-amx` for `nvidia,tegra210-amx`, `nvidia,tegra194-amx`, and `nvidia,tegra264-amx`.
- Exposes input DAIs `AMX-RX-CIF1` through `AMX-RX-CIF4` and output DAI `AMX-TX-CIF`.
- DAPM routes connect each RX path from XBAR into AMX and connect the TX output back to XBAR.
- Tegra264 extends byte-map controls and channel width; Tegra194 adds auto-disable frame-period support on the Tegra210 register layout.

## Risks
- Static DAI channel maxima are mutated at probe time; mixed-SoC multi-instance systems could observe shared static state.
- Runtime resume must rewrite map RAM after regcache sync because hardware RAM is accessed through a sequential port, not ordinary cached registers.
- The byte-map disabled value relies on the mask bit rather than the byte array, so direct map inspection can be misleading.
- Auto-disable register offsets differ by SoC; wrong `reg_offset` or regmap config would write frame-period values to invalid registers.
- `WAIT_ON_ANY` is forced on every resume, so any future dependency mode would need explicit state tracking.

## Test/Build Signals
- Build validates all DAI/control tables, SoC data, and regmap switch ranges.
- Probe should register the AMX component and all five DAIs for each compatible.
- Runtime tests should configure byte maps, route all four input streams, verify merged output, suspend/resume, and retest map persistence.
- Failure signals include `failed to stop AMX`, `failed to reset AMX`, unsupported format errors, invalid component-control registration, and regmap initialization failures.
