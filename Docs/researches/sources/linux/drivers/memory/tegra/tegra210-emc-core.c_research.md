# Research: sources/linux/drivers/memory/tegra/tegra210-emc-core.c

## Purpose

This file is the main Tegra210 EMC platform driver. It attaches reserved-memory timing tables to the EMC clock provider, selects the clock-change sequence, performs rate changes, supports periodic training and temperature-driven refresh changes, exposes debugfs controls, registers a thermal cooling device, and handles suspend/resume clock-provider detach and restore.

## Important APIs/data structures

- `tegra210_emc_sequences` lists supported clock-change sequence implementations; currently it includes `tegra210_emc_r21021`.
- `tegra210_emc_table_register_offsets` maps timing-table register arrays to hardware offsets.
- Timer callbacks `tegra210_emc_train()` and `tegra210_emc_poll_refresh()` run periodic compensation and DRAM temperature polling.
- `tegra210_emc_set_refresh()` switches among nominal, 2x, 4x, and throttle refresh modes, using derated timing tables when needed.
- `tegra210_emc_set_rate()` is the clock-provider callback that validates timing entries, enforces clock-change spacing, and invokes the selected sequence.
- Exported helpers such as `tegra210_emc_mrr_read()`, `tegra210_emc_do_clock_change()`, `tegra210_emc_find_timing()`, `tegra210_emc_wait_for_update()`, `tegra210_emc_timing_update()`, DLL helpers, power-ramp helpers, and compensation helpers are used by the sequence file.
- Debugfs exposes `available_rates`, `min_rate`, `max_rate`, and `temperature`.

## Control flow

Probe gets the EMC clock, MC handle, base and per-channel MMIO resources, detects device count, DRAM type, and channel count, then attaches named reserved-memory tables `"nominal"` and optional `"derated"`. It validates table ordering and voltage monotonicity, selects the current timing based on the live EMC clock, chooses a matching sequence by table revision, builds clock-provider configs, and attaches to the Tegra210 EMC clock. It then initializes timers, debugfs, and a thermal cooling device. Rate changes enter through the clock provider, set `emc->next`, delay if the prior change was too recent, lock the EMC state, execute the sequence, update `emc->last`, and unlock.

## Dependencies

The file depends on Linux clock, Tegra clock, debugfs, delay, OF reserved memory, platform, thermal, timers, spinlocks, and module APIs. It uses Tegra fuse/MC support and local Tegra210 EMC and MC register headers. Timing data is not parsed from normal device-tree properties here; it is mapped from reserved memory by `tegra210-emc-table.c`.

## Integration points

The reserved-memory table file populates `emc->nominal`, `emc->derated`, and `emc->num_timings` through reserved-memory device init callbacks. The Tegra210 clock driver calls `tegra210_emc_set_rate()` through `tegra210_clk_emc_attach()`. The sequence file calls the exported helpers in this core. Thermal integration exposes a cooling device named `"emc"` that starts or stops refresh polling. Debugfs allows manual rate limits and temperature override. Suspend detaches the clock provider after forcing 204 MHz, then resume reattaches and restores the previous rate.

## Risks

Probe fails if the current EMC clock has no matching timing-table entry, if table revisions are unsupported, or if nominal/derated table counts mismatch. Rates above 204 MHz require `timing->trained`, so incomplete training data blocks high-rate changes. Many helpers busy-wait with microsecond polling and some loops wait until hardware bits change, making hardware lockups visible as warnings or hangs. Refresh throttling swaps timing-table bases while preserving the current index, so nominal and derated tables must remain aligned. Debugfs temperature override uses zero as "read hardware", so it cannot force state zero distinctly from hardware polling.

## Test/build signals

Build must include the Tegra210 EMC table and sequence objects plus the Tegra210 clock integration symbols. Runtime checks include successful reserved-memory attachment for `"nominal"`, optional `"derated"` validation, `available_rates` listing in debugfs, rate changes through the clock framework, thermal cooling state toggling refresh polling, periodic training at table-marked rates, and suspend/resume preserving the EMC rate. Key failure logs include missing table entries, unsupported sequence revision, attach/detach failures, timing update warnings, and clock-change completion warnings.
