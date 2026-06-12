# Research: sources/linux/drivers/soc/tegra/fuse/speedo-tegra20.c

## Purpose

This file derives Tegra20 CPU and SoC process IDs from spare fuse bits and SKU/revision rules. It handles Tegra20's redundant speedo bit encoding and fills the early global SKU data used by power and clock code.

## Important APIs/data structures

- `tegra20_init_speedo_data()`: public initializer called by `tegra20_fuse_init()`.
- `cpu_process_speedos` and `soc_process_speedos`: process-corner threshold tables indexed by speedo ID.
- `SPEEDO_ID_SELECT_0()` and `SPEEDO_ID_SELECT_1()`: SKU/revision rules for selecting one of three speedo ID groups.
- Spare-bit constants for CPU and SoC speedo fields, including redundant bit offsets.

## Control flow

The initializer first selects `soc_speedo_id` based on revision and SKU. It then reconstructs the CPU speedo value by iterating from MSB to LSB, ORing each primary spare fuse bit with its redundant counterpart, shifting into an accumulator, and multiplying by four. The computed value is compared against the selected CPU threshold row to set `cpu_process_id`.

The same reconstruction pattern is repeated for the SoC speedo spare bits, then compared against SoC thresholds to set `soc_process_id`.

## Dependencies

The file depends on `tegra_fuse_read_spare()` from the common fuse driver, early `tegra_sku_info` contents, Linux diagnostic/build helpers, and Tegra public fuse definitions.

## Integration points

`tegra20_fuse_soc.speedo_init` points to this function. The resulting speedo/process fields are mixed into randomness by `fuse-tegra20.c` and used by Tegra20 regulator coupling functions to select nominal CPU/core voltages.

## Risks

The spare-bit loops rely on exact bit positions and redundant offsets; any mismatch changes process classification. CPU speedo ID is not explicitly set here, while `soc_speedo_id` drives both CPU and SoC threshold row selection. Unknown or new SKU behavior falls into the existing selection macros rather than an explicit warning path.

## Test/build signals

Build coverage requires `CONFIG_ARCH_TEGRA_2x_SOC`. Runtime signals include debug logs for CPU and core speedo values, plausible process IDs in common fuse boot output, and correct Tegra20 regulator nominal voltage choices based on `soc_speedo_id`.
