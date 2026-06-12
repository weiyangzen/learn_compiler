# Research: sources/linux/sound/soc/tegra/tegra210_sfc.h

## Purpose
This header defines the Tegra210 SFC register map, coefficient RAM constants, path enum, and driver-private state for the SFC implementation.

## Important APIs/Data Structures
The register definitions cover RX and TX XBAR-facing status/interrupt/CIF/frequency registers, global enable/reset/clock/status/interrupt registers, coefficient RAM enable, and config RAM control/data.

`TEGRA210_SFC_NUM_RATES` defines the dimensions of the sample-rate table. `TEGRA210_SFC_COEF_RAM_DEPTH` defines the number of coefficient words written per conversion. RAM control bits describe write, address-init, and sequential-access programming.

`enum tegra210_sfc_path` distinguishes RX and TX path settings. `struct tegra210_sfc` stores mono/stereo conversion settings per path, input/output sample-rate indices, and the regmap.

## Control Flow
The header has no executable flow. Its path enum controls which conversion setting array element is used when programming RX versus TX CIFs, and its rate/depth constants control coefficient table dimensions in the C file.

## Dependencies
The header relies on kernel integer types and `BIT()` from included kernel headers in the C translation unit. It is consumed by `tegra210_sfc.c`.

## Integration Points
The register constants connect the SFC platform driver to hardware, while `struct tegra210_sfc` is the private state bound to the platform device and ASoC component.

## Risks
`TEGRA210_SFC_NUM_RATES` must remain synchronized with both `tegra210_sfc_rates[]` and the two-dimensional coefficient table. The header does not encode valid rate values, so table consistency is entirely enforced in the C file.

## Test/Build Signals
Build checks should catch coefficient table dimension mismatches. Runtime validation should verify RX/TX path array indexing and that coefficient RAM writes use exactly `TEGRA210_SFC_COEF_RAM_DEPTH` words.
