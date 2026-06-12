# Research: sources/linux/sound/soc/tegra/tegra210_mbdrc.h

## Purpose
This header defines the Tegra210 MBDRC register map, bitfields, parameter layout, and the small API surface used by the OPE driver to initialize and program the compressor sub-block.

## Important APIs/Data Structures
The file declares register offsets from the MBDRC base, including global control/status registers, filter-parameter registers repeated for three bands, and RAM control/data registers. `TEGRA210_MBDRC_MAX_REG` accounts for the repeated filter-parameter stride.

`struct tegra210_mbdrc_band_params` describes one band of compressor parameters: band id, IIR stages, attack/release constants, input/output thresholds, five ratios, makeup and gain state parameters, and `biquad_params` sized for `TEGRA210_MBDRC_MAX_BIQUAD_STAGES * 5`.

`struct tegra210_mbdrc_config` groups global MBDRC settings and `band_params[MBDRC_NUM_BAND]`. The public functions are `tegra210_mbdrc_regmap_init()`, `tegra210_mbdrc_component_init()`, and `tegra210_mbdrc_hw_params()`.

## Control Flow
The header itself has no executable control flow. It shapes control flow in `tegra210_mbdrc.c` by defining how global registers, per-band register strides, and coefficient RAM sizes are iterated. The enum order is explicitly tied to the order of band-specific hardware registers.

## Dependencies
The declarations depend on `linux/platform_device.h` for regmap init plumbing and `sound/soc.h` for component types. The header is consumed by `tegra210_mbdrc.c` and `tegra210_ope.c`.

## Integration Points
The exported functions let `tegra210_ope.c` create the MBDRC regmap from a DT child, add MBDRC ALSA controls to the OPE component, and load coefficients during OPE stream configuration. Register masks in this header are also used directly by control handlers for ALSA mixer control packing.

## Risks
The structure layout comment warns that field order and size match hardware RAM layout, so changes to the structs can silently corrupt coefficient programming. Several masks use full-width expressions such as `0xffffffff << 0`, which are fine at shift zero but would be risky if copied to nonzero shifts. MBDRC master volume exposes signed min/max semantics that must stay aligned with the register encoding used in the C file.

## Test/Build Signals
This header should be build-checked together with `tegra210_mbdrc.c` and `tegra210_ope.c`. Tests should validate that the three-band enum order matches the hardware register stride and that all byte-control sizes match the expected RAM/register payload sizes.
