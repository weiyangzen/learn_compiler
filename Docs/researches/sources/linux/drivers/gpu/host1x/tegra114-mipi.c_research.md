# Research: sources/linux/drivers/gpu/host1x/tegra114-mipi.c

## Purpose
This file implements the Tegra MIPI calibration provider used by host1x display/camera clients. It owns the MIPI_CAL register block, exposes `struct tegra_mipi_ops`, and handles pad power, lane calibration setup, calibration start, and calibration completion polling for Tegra114, Tegra124, Tegra132, and Tegra210 compatible devices.

## Important APIs/Data Structures
- `struct tegra_mipi_pad` maps one logical pad bit to its data-lane and optional clock-lane calibration register.
- `struct tegra_mipi_soc` captures SoC-specific lane maps, clock-lane availability, clock override behavior, vclamp requirements, bias-pad levels, and calibration tuning values.
- `struct tegra_mipi` is the provider private state: SoC data, MMIO base, device, prepared clock, register mutex, and `usage_count`.
- `tegra114_mipi_ops` exports `.enable`, `.disable`, `.start_calibration`, and `.finish_calibration` to the Tegra MIPI framework via `devm_tegra_mipi_add_provider()`.
- `tegra_mipi_driver` is the platform driver matched by `nvidia,tegra114-mipi`, `nvidia,tegra124-mipi`, `nvidia,tegra132-mipi`, and `nvidia,tegra210-mipi`.

## Control Flow
Probe matches device-tree compatible data, allocates `struct tegra_mipi`, maps the first resource, initializes the mutex, obtains a prepared clock with `devm_clk_get_prepared()`, stores driver data, and registers the MIPI provider. Consumers call `enable()`, which increments `usage_count` under `mipi->lock` and powers up shared bias regulators on the first user. `disable()` decrements the same counter and powers down when the last user leaves.

Calibration is split into start and finish. `start_calibration()` enables the clock, locks the register block, programs bias settings and per-pad data/clock lane config based on `mipidev->pads`, programs noise filter/prescale/clock override in `MIPI_CAL_CTRL`, clears pending status, asserts `MIPI_CAL_CTRL_START`, and waits 75-80 us. It deliberately leaves the mutex held and clock enabled. `finish_calibration()` polls `MIPI_CAL_STATUS` until calibration is no longer active and done is set, then unlocks and disables the clock.

## Dependencies
The file depends on Linux platform, clock, I/O, polling, mutex, device-tree, and managed allocation APIs. It uses `<linux/tegra-mipi-cal.h>` for the public MIPI provider/consumer contract and `"dev.h"` for the exported platform driver declaration. Hardware behavior is encoded through local MIPI_CAL register offsets and bit fields.

## Integration Points
The provider is consumed by Tegra display or camera blocks that hold a `struct tegra_mipi_device` and a pad bitmask. It integrates with device tree through compatible strings, with the clock framework for the calibration clock, with platform MMIO resources for the register block, and with the Tegra MIPI calibration framework through `devm_tegra_mipi_add_provider()`. The global `tegra_mipi_driver` is intended to be registered from the host1x driver set.

## Risks
- `tegra114_mipi_disable()` pre-decrements `usage_count`; an unbalanced disable can underflow the unsigned counter and skip power-down behavior.
- `start_calibration()` and `finish_calibration()` share an implicit lock/clock lifetime contract. If a caller fails to call finish after a successful start, the mutex remains locked and the clock remains enabled.
- SoC pad tables include shared clock-lane registers and zero clock entries; incorrect pad bitmasks or SoC data can program unintended lanes.
- `tegra114_mipi_power_down()` enables the clock but does not disable it before returning, which depends on the prepared/enable lifecycle expected by this provider and should be scrutinized when changing power sequencing.

## Test/Build Signals
Build coverage comes from compiling the host1x Tegra MIPI platform driver with the relevant Tegra/host1x configuration. Runtime signals include successful provider registration, no `failed to get clock` probe error, balanced enable/disable use, and `readl_relaxed_poll_timeout()` returning success from `finish_calibration()` rather than a timeout.
