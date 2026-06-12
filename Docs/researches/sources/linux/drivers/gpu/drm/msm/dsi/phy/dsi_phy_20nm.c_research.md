# Research: sources/linux/drivers/gpu/drm/msm/dsi/phy/dsi_phy_20nm.c

## Purpose

This file implements the MSM 20 nm DSI PHY enable/disable path. It has no local PLL clock implementation; it focuses on D-PHY timing register programming, regulator-control register sequencing, lane setup, strength programming, and usecase-dependent bit clock selection.

## Important APIs/Data Structures

- `dsi_20nm_dphy_set_timing()` writes calculated `struct msm_dsi_dphy_timing` fields into the 20 nm timing control registers.
- `dsi_20nm_phy_regulator_ctrl()` enables or disables the PHY regulator block and switches between LDO and non-LDO programming based on `phy->regulator_ldo_mode`.
- `dsi_20nm_phy_enable()` calculates common D-PHY timings and programs strength, global test, lane, clock-lane, timing, and control registers.
- `dsi_20nm_phy_disable()` clears PHY control and disables the regulator block.
- `dsi_phy_20nm_cfgs` exposes the cfg with `vddio` and `vcca` supplies, `has_phy_regulator = true`, two IO starts, and enable/disable ops.

## Control Flow

Enable first calls `msm_dsi_dphy_timing_calc()` and aborts on invalid clocks or timing failure. It enables the internal regulator settings, writes global strength, adjusts `BITCLK_HS_SEL` depending on PHY ID and standalone usecase, initializes four data lanes and the clock lane with fixed register values, writes timing controls, clears secondary control, writes strength, uses `wmb()` to ensure ordering, and finally enables the PHY through `PHY_CTRL_0`. Disable clears `PHY_CTRL_0` and turns off regulator calibration power.

## Dependencies

The file depends on common `dsi_phy.h`, DSI register definitions in `dsi.xml.h` and `dsi_phy_20nm.xml.h`, and the common platform driver's regulator/runtime-PM wrapper. It assumes `reg_base` is mapped because the cfg marks `has_phy_regulator`.

## Integration Points

`dsi_phy.c` selects `dsi_phy_20nm_cfgs` for the `qcom,dsi-phy-20nm` compatible when the matching Kconfig option is enabled. The common enable wrapper supplies regulators and runtime PM, then calls this file's enable op and copies the shared timing fields calculated here back to the DSI host.

## Risks

Register values are largely static and assume a four-data-lane configuration. There is no PLL save/restore or clock-provider setup in this file, so the surrounding DSI clock arrangement must come from elsewhere. The LDO/non-LDO branch depends on the optional DT boolean parsed by the common driver. Bit-clock selection behavior changes with PHY ID and usecase, which can break dual-DSI if usecase is wrong.

## Test/Build Signals

Build coverage requires `CONFIG_DRM_MSM_DSI_20NM_PHY` and matching XML register headers. Runtime validation includes successful probe with `dsi_phy_regulator`, timing calculation for the requested bit/escape clocks, clean PHY enable/disable with write ordering, correct behavior in standalone versus dual-DSI usecases, and stable panel link training under both LDO and non-LDO regulator modes.
