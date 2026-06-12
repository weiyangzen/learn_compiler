# Research: sources/linux/drivers/phy/eswin/phy-eic7700-sata.c

## Purpose

This file implements a generic PHY provider for the ESWIN EIC7700 SATA PHY. It programs SATA PHY tuning registers, controls the PHY clock and reset, waits for PHY readiness, and exposes init/exit hooks to SATA host consumers.

## Important APIs and Data Structures

- `struct eic7700_sata_phy` stores TX amplitude and pre-emphasis tuning arrays for SATA Gen1/Gen2/Gen3, a reset array, a regmap, the PHY clock, and the generic PHY handle.
- `eic7700_sata_phy_regmap_config` describes a 32-bit MMIO regmap with stride 4 and `SATA_LOS_IDEN` as the maximum register.
- `wait_for_phy_ready()` wraps `regmap_read_poll_timeout()`.
- `eic7700_sata_phy_ops` implements `.init` and `.exit`.
- `eic7700_get_tuning_param()` reads optional `eswin,tx-amplitude-tuning` and `eswin,tx-preemph-tuning` arrays, with defaults for all three SATA generations.

## Control Flow

`eic7700_sata_phy_probe()` allocates state, maps the MMIO resource with `platform_get_resource()` and `devm_ioremap()`, initializes the MMIO regmap, reads tuning parameters, acquires the `phy` clock, obtains an exclusive reset-control array, creates a generic PHY, stores driver data, and registers an OF PHY provider.

`eic7700_sata_phy_init()` enables the PHY clock and writes the required register sequence: selects PHY clock/reset source, writes amplitude and pre-emphasis tuning values, configures LOS level/bias, requests AXI low-power control, enables repeated/pad reference clock behavior, programs MPLL multiplier, delays briefly, deasserts reset, then polls `SATA_P0_PHY_STAT` for `SATA_P0_PHY_READY`.

If any post-clock-enable step fails, init disables the clock before returning. `eic7700_sata_phy_exit()` asserts reset and disables the clock.

## Dependencies

The driver depends on generic PHY, regmap MMIO, reset controls, clocks, platform devices, OF properties, bitfield helpers, polling helpers, and MMIO resource mapping. It matches `eswin,eic7700-sata-phy`.

The source comments state that it avoids `devm_platform_ioremap_resource()` because the SATA PHY address region overlaps an HSP clock-and-reset region already claimed by another driver.

## Integration Points

SATA host controller device-tree nodes can reference this PHY through the simple OF PHY provider. Board-specific analog tuning can be supplied via two three-element arrays: `eswin,tx-amplitude-tuning` and `eswin,tx-preemph-tuning`.

The driver integrates with a clock provider through clock name `phy` and with a reset provider through an exclusive reset-control array.

## Risks

The manual `devm_ioremap()` path intentionally bypasses resource claiming. This avoids overlap conflicts but also relies on external coordination with the HSP clock/reset driver.

Tuning arrays are accepted without range validation before `FIELD_PREP()`. Oversized values would be masked into register fields, which may hide bad device-tree data.

Init deasserts reset only after register programming and a short delay. If `SATA_P0_PHY_READY` never asserts, the code disables the clock but does not explicitly reassert reset in that failure path.

## Test and Build Signals

Build signal: `CONFIG_PHY_EIC7700_SATA=y/m` compiles `phy-eic7700-sata.o`.

Runtime success signals are successful regmap creation, clock acquisition, reset-array acquisition, PHY provider registration, and no `PHY READY check failed` message during PHY init. Hardware tests should cover link training at SATA Gen1, Gen2, and Gen3 with default tuning and with board-provided tuning arrays.
