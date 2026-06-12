# Research: sources/linux/drivers/regulator/qcom-refgen-regulator.c

## Purpose
This platform driver exposes Qualcomm REFGEN as a regulator. It supports two hardware styles: SDM845-style enable/disable using bandgap and bias control registers, and SM8250-style enable/disable using a power-down control register.

## Important APIs/Data Structures
The file defines two `struct regulator_desc` instances: `sdm845_refgen_desc` with custom enable/disable/is_enabled operations, and `sm8250_refgen_desc` with generic regmap enable helpers. `qcom_refgen_regmap_config` describes a 32-bit MMIO regmap with 4-byte stride. SDM845 helpers program `REFGEN_REG_BG_CTRL` and `REFGEN_REG_BIAS_EN`; SM8250 uses `REFGEN_REG_PWRDWN_CTRL5`.

## Control Flow
`qcom_refgen_probe()` selects a descriptor from OF match data, maps the MMIO resource, initializes an MMIO regmap, reads regulator init data from the device node, and registers the regulator. SDM845 enable first enables BG control then bias; disable reverses that sequence. `qcom_sdm845_refgen_is_enabled()` checks both fields. SM8250 uses regulator core regmap helpers through descriptor fields.

## Dependencies
The driver depends on platform devices, OF matching, MMIO resource mapping, regmap-mmio, regulator core, and OF regulator init data. It uses bitfield helpers for packed register fields.

## Integration Points
OF compatibles are `qcom,sdm845-refgen-regulator` and `qcom,sm8250-refgen-regulator`. The regulator node itself supplies constraints and the MMIO resource. Consumers use the regulator named `refgen`.

## Risks
The SDM845 enable, disable, and is-enabled helpers ignore regmap read/write return values and always return success or a boolean based on possibly stale `val`. There is no voltage-list operation because REFGEN is treated as a fixed functional supply rather than a selectable voltage source. Probe fails when regulator init data is absent.

## Test/Build Signals
Build with OF, MMIO REGMAP, and REGULATOR support. Runtime checks should cover both compatible strings, successful MMIO mapping, regulator init-data parsing, SDM845 two-register enable/disable sequencing, SM8250 regmap enable bit behavior, and the 5 microsecond enable-time behavior.
