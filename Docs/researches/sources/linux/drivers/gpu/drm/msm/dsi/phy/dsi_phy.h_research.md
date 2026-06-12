# Research: sources/linux/drivers/gpu/drm/msm/dsi/phy/dsi_phy.h

## Purpose

This header defines the private contract between the common MSM DSI PHY driver and the individual PHY generation implementations. It centralizes the ops table, per-SoC configuration shape, common PHY instance state, D-PHY timing data, exported config declarations, and timing-calculation prototypes.

## Important APIs/Data Structures

- `struct msm_dsi_phy_ops` contains generation-specific callbacks for PLL init, PHY enable/disable, PLL save/restore, continuous-clock control, and optional DT parsing.
- `struct msm_dsi_phy_cfg` describes regulators, ops, PLL rate bounds, physical base-address tables used for ID detection, DSI instance count, quirks, and optional extra resource windows.
- `struct msm_dsi_dphy_timing` stores calculated timing register values plus shared host timings and v2-only half-byte/prep-delay fields.
- `struct msm_dsi_phy` is the per-device state: platform device, mapped common/PLL/regulator/lane bases and sizes, supplies, timing, cfg, tuning data, usecase, LDO/CPHY flags, VCO clock, provided clocks, and PLL state-save flag.
- The file declares all per-generation cfg symbols from 28 nm through newer 3 nm/4 nm/5 nm variants and declares common D-PHY/CPHY timing calculators.

## Control Flow

There is no executable control flow in the header, but the types define the runtime path used elsewhere. The common platform driver fills `struct msm_dsi_phy`, selects a `struct msm_dsi_phy_cfg` through OF match data, and invokes callbacks in `struct msm_dsi_phy_ops`. Generation files initialize `provided_clocks`, program registers through the mapped bases in `struct msm_dsi_phy`, and store calculated values in `struct msm_dsi_dphy_timing`.

## Dependencies

The header depends on clock-provider, regulator, delay, DT clock binding, and DSI internal declarations from `dsi.h`. It assumes `DSI_MAX`, `DSI_PIXEL_PLL_CLK`, `struct msm_dsi_phy_clk_request`, `struct msm_dsi_phy_shared_timings`, and `enum msm_dsi_phy_usecase` are provided by the surrounding DSI subsystem.

## Integration Points

Generation-specific source files include this header to implement their `msm_dsi_phy_cfg` objects and callback functions. The common `dsi_phy.c` uses the exported cfg symbols in its OF match table and consumes the callback table. DSI host code relies on the common helper prototypes declared elsewhere but backed by the state structures defined here.

## Risks

Changing field layout or callback semantics affects every DSI PHY generation file. Adding a new cfg declaration without a matching definition or Kconfig-guarded OF match entry will break builds. The static `DSI_LANE_MAX` and `NUM_PROVIDED_CLKS` assumptions must match DSI host expectations and clock binding indices.

## Test/Build Signals

Build signals are primarily compile-time: all generation files must agree on the struct definitions, exported cfg names must resolve, and clock indices must compile against DT bindings. Runtime validation is indirect through successful probe, clock provider registration, PLL operations, and PHY enable paths for each compatible string.
