# Research: sources/linux/sound/soc/tegra/tegra186_asrc.h

## Purpose
This header defines the Tegra186 ASRC register map, bit fields, hardware limits, SoC constants, and private state structures used by the ASRC driver.

## Important APIs and Data Structures
Register offsets cover per-stream configuration, ratio integer/fractional parts, thresholds, RX/TX CIF controls, enable/reset/status, stream buffers, and global ASRC registers. Constants define stream stride, maximum lane count, register-limit boundary, ratio-source values, default threshold and compensation values, and Tegra186/Tegra264 ARAM base addresses.

`struct tegra186_asrc_lane` stores per-stream user/control state: ratio integer and fractional parts, ratio source, hardware compensation disable, and input/output thresholds. `struct tegra_asrc_soc_data` carries the SoC ARAM start address. `struct tegra186_asrc` ties SoC data, lane array, and regmap together.

## Control Flow
The header has no executable control flow. The C file uses these definitions to generate per-lane register addresses, validate regmap access, initialize defaults, program CIF controls, and restore software ratios after runtime resume.

## Dependencies
The header depends on Linux integer types and `struct regmap` being visible to includers. It is consumed directly by `tegra186_asrc.c`.

## Integration Points
The definitions are the contract between the ASRC implementation, regmap validation, DAPM widgets, mixer controls, and Tegra186/Tegra264 OF match data. `TEGRA186_ASRC_STREAM_MAX` controls the size of per-lane software state and the number of generated stream defaults.

## Risks
Incorrect register offsets or masks can corrupt adjacent ASRC lanes or global control registers. Stream count, stride, and limit constants must agree or register validation and lane ID derivation break. SoC ARAM base addresses are required during runtime resume and must match hardware.

## Test and Build Signals
Build signals are clean compilation of `tegra186_asrc.c` against all macros and structures. Runtime signals include valid regmap reads/writes for stream and global registers, lane defaults covering all six conversion lanes, and successful resume setup using the selected SoC ARAM address.
