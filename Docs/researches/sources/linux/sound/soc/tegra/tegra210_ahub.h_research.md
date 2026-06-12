# Research: sources/linux/sound/soc/tegra/tegra210_ahub.h

## Purpose
This header defines the Tegra AHUB/XBAR register partition layout, valid route masks, route-control macros, generic XBAR DAI macro, and SoC/runtime state structures used by the AHUB component.

## Important APIs/Data Structures
- SoC constants for XBAR partition offsets, RX stride, audio RX counts, register masks, update register counts, and max register addresses.
- AXBAR register offset constants for ADMAIF, I2S, DMIC-adjacent, SFC, MIXER, OPE, MVC, AMX, ADX, ASRC, DSPK, SPDIF, and other route sinks.
- `MUX_REG(id)` and `MUX_VALUE(npart, nbit)`: translate logical mux ids and partition/bit positions into register offsets and enum values.
- `SOC_VALUE_ENUM_WIDE` and `SOC_VALUE_ENUM_WIDE_DECL`: create value-based ASoC enums for multi-register mux controls.
- `MUX_ENUM_CTRL_DECL*`: generate DAPM enum controls for Tegra210, Tegra186/Tegra234, and Tegra264 mux text/value tables.
- `WIDGETS`, `TX_WIDGETS`, and `DAI`: standardize XBAR DAPM widgets and DAI capabilities.
- `struct tegra_ahub_soc_data` and `struct tegra_ahub`: SoC metadata and runtime state.

## Control Flow
This header has no executable flow. Its macros are expanded by `tegra210_ahub.c` to declare controls, widgets, DAIs, route tables, regmap writeability ranges, and per-SoC data. The partition constants determine how the mux get/put callbacks walk and update route registers.

## Dependencies
- Requires ALSA SoC type and macro definitions through the C file.
- Uses Linux bit/rounding helpers indirectly in generated enum definitions.
- The generated controls depend on `tegra_ahub_get_value_enum` and `tegra_ahub_put_value_enum` implemented in the C file.

## Integration Points
- Defines the central naming and register conventions for the Tegra AHUB crossbar.
- The `DAI` macro fixes all XBAR DAIs to 1..32 channels, 8 kHz..192 kHz, and S8/S16/S24/S32 formats.
- SoC mask constants protect invalid route bits during mux updates.
- Max register address constants bound the regmap for each SoC generation.

## Risks
- `TEGRA_XBAR_UPDATE_MAX_REG` is set to the Tegra264 maximum, so smaller SoCs rely on `reg_count` and masks to avoid touching unused partitions.
- A mismatch between mux value arrays and text arrays in the C file would expose incorrect control choices.
- Partition sizes differ for Tegra264 versus earlier SoCs; using the wrong `xbar_part_size` corrupts route register addressing.
- The generated DAI/widget names are string contracts with child drivers and machine descriptions.

## Test/Build Signals
- Build catches most macro expansion and type compatibility issues in the AHUB C file.
- Runtime route testing should validate that selecting each source writes only masked bits in the expected partition register.
- Device-tree compatible tests should verify max register ranges and partition offsets for Tegra210, Tegra186/Tegra234, and Tegra264.
