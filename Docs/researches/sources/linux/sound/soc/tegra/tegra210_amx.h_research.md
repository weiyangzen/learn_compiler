# Research: sources/linux/sound/soc/tegra/tegra210_amx.h

## Purpose
This header defines Tegra AMX register offsets, control bit fields, map RAM layout constants, auto-disable registers, channel limits, and driver state structures for the AMX multiplexer implementation.

## Important APIs/Data Structures
- Register offsets for RX/TX status, interrupts, CIF controls, enable/reset/clock/status, control, output byte enables, CYA, map RAM control/data, and frame-period timeout registers.
- Tegra264-specific shifted registers for stream auto-disable, map RAM, frame-period timeout, and data paths.
- Control bit fields for master RX selection, RX dependency mode, map RAM sequential write, and soft reset.
- Map encoding shifts for stream, word, and byte numbers.
- RAM depth, byte-mask count, max channel, and auto-disable offset constants for Tegra210 and Tegra264.
- `enum TEGRA210_AMX_WAIT_ON_ALL` / `TEGRA210_AMX_WAIT_ON_ANY`: RX dependency mode values.
- `struct tegra210_amx_soc_data` and `struct tegra210_amx`: SoC metadata and runtime state.

## Control Flow
The header has no direct control flow. The C implementation uses these constants to size memory allocations, configure DAI channel maxima, validate regmap access, program CIF registers, write map RAM, and enable optional stream auto-disable handling.

## Dependencies
- Consumed by `tegra210_amx.c`, which supplies Linux and ALSA type definitions.
- `struct tegra210_amx_soc_data` references `struct regmap_config` and `struct snd_kcontrol_new`.

## Integration Points
- The map RAM constants define the hardware byte routing contract used by AMX byte-map controls.
- `TEGRA_AMX_OUT_DAI_ID` must match the output DAI's position in the C file's static DAI array.
- Tegra194 and Tegra264 auto-disable support depends on the frame-period constants and offsets in this header.
- Channel maximum constants determine whether the C file selects `tegra_set_cif` or `tegra264_set_cif`.

## Risks
- Frame-period register ranges are close to Tegra264 map RAM offsets, so SoC-specific offsets must remain exact.
- A mismatch between byte-mask count and exposed controls can cause byte-map controls to index beyond allocated state.
- Incorrect channel max constants can break wide-channel CIF programming or under-advertise hardware capabilities.
- RX dependency bit values are shared with resume-time policy in the C file.

## Test/Build Signals
- Build should catch missing or renamed constants through C file regmap ranges and DAI setup.
- Runtime validation should program map entries near the highest supported index for each SoC.
- Auto-disable tests on supported SoCs should verify frame-period registers are written during input `hw_params`.
