# Research: sources/linux/drivers/clk/samsung/clk-exynos-audss.c

## Purpose

This file implements a dedicated clock controller driver for the Exynos Audio Subsystem (AUDSS). It registers a small onecell clock provider for audio-domain muxes, dividers, and gates, with minor per-SoC variation across Exynos4210/5250, Exynos5410, and Exynos5420. Compared with the large CMU description files, this is a self-contained platform driver that directly uses generic CCF registration functions.

## Important APIs and Data Structures

- Global driver state:
  - `reg_base`: MMIO base for AUDSS registers.
  - `clk_data`: `struct clk_hw_onecell_data` published to OF consumers.
  - `epll`: optional parent clock that must be enabled on some variants before register access.
- `struct exynos_audss_clk_drvdata`: per-compatible feature flags:
  - `has_adma_clk`
  - `has_mst_clk`
  - `enable_epll`
  - `num_clks`
- Registration and teardown helpers:
  - `exynos_audss_clk_probe()`
  - `exynos_audss_clk_teardown()`
  - `exynos_audss_clk_remove()`
- PM helpers:
  - `exynos_audss_clk_suspend()`
  - `exynos_audss_clk_resume()`
- Key CCF registration calls:
  - `clk_hw_register_mux()`
  - `clk_hw_register_divider()`
  - `clk_hw_register_gate()`
  - `of_clk_add_hw_provider()`

## Control Flow

Probe begins by selecting a variant from `exynos_audss_clk_of_match[]`, mapping the register resource, allocating the onecell clock table, and resolving optional named parent clocks such as `pll_ref`, `pll_in`, `cdclk`, `sclk_audio`, and `sclk_pcm_in`. If the variant requires EPLL support, probe enables that parent before touching AUDSS registers.

The driver then enables runtime PM with an initial usage count held to prevent suspension during registration. It registers:

- two muxes: `mout_audss` and `mout_i2s`
- three dividers: `dout_srp`, `dout_aud_bus`, `dout_i2s`
- a set of gates for SRP, I2S, PCM, and optionally ADMA

After verifying that all `clk_hw_register_*()` calls succeeded, it exposes the onecell provider through `of_clk_add_hw_provider()` and drops the runtime-PM reference.

Removal deletes the provider, unregisters the mux/divider/gate clocks in order via `exynos_audss_clk_teardown()`, disables runtime PM, and disables EPLL if it had been enabled. Suspend/resume just save and restore the three local AUDSS registers.

## Dependencies

- Generic Linux CCF APIs, OF provider support, runtime PM, and platform-driver infrastructure.
- DT clock IDs from `<dt-bindings/clock/exynos-audss-clk.h>`.
- Named parent clocks supplied by the surrounding clock topology: `pll_ref`, `pll_in`, `cdclk`, `sclk_audio`, and `sclk_pcm_in`.

## Integration Points

- Device tree compatibles:
  - `samsung,exynos4210-audss-clock`
  - `samsung,exynos5250-audss-clock`
  - `samsung,exynos5410-audss-clock`
  - `samsung,exynos5420-audss-clock`
- Publishes a onecell clock provider for AUDSS-local consumers.
- Relies on external parent clock names to specialize the mux-parent arrays at probe time rather than hard-coding every source.
- Uses runtime PM and late system-sleep PM ops, so power-management behavior is part of the integration contract.

## Risks

- Several core state variables are file-global rather than per-device (`reg_base`, `clk_data`, `epll`), which makes the driver assume a single active instance.
- `has_mst_clk` exists in variant data but is not used in the visible code path, which suggests either an incomplete feature path or stale configuration surface.
- Probe performs partial registration and then tears down on failure; the teardown order assumes the clock ID layout matches the registration order ranges exactly.
- If required external parent clocks are missing, the driver falls back to default names for some mux parents, which may compile and probe but still describe an unintended clock graph.

## Test/Build Signals

- No built-in tests are present. Build success depends on CCF registration APIs and the AUDSS DT binding constants.
- Runtime signals include successful provider registration, absence of "failed to register clock" or "failed to add clock provider" messages, and working suspend/resume register restore.
- PM behavior is observable through runtime suspend/resume and the explicit EPLL prepare/enable path for variants that require it.
