# Research: sources/linux/drivers/gpu/drm/msm/dsi/phy/dsi_phy.c

## Purpose

This file provides the common MSM DSI PHY platform driver and shared timing calculators used by the generation-specific PHY implementations. It maps PHY resources from device tree, registers PLL-provided clocks, handles runtime power and regulators around PHY enable/disable, and exposes helper entry points for usecase selection, continuous clock control, PLL state save/restore, and debug snapshots.

## Important APIs/Data Structures

- `msm_dsi_dphy_timing_calc()`, `_v2()`, `_v3()`, and `_v4()` calculate D-PHY timing register values from `struct msm_dsi_phy_clk_request`.
- `msm_dsi_cphy_timing_calc_v4()` calculates the reduced C-PHY timing set used by modern PHY v4 hardware.
- `dsi_phy_dt_match[]` maps compatible strings to `struct msm_dsi_phy_cfg` instances defined in the per-process-node files.
- `dsi_phy_driver_probe()` allocates `struct msm_dsi_phy`, maps named resources, parses optional DT properties, gets supplies, initializes runtime PM/PM clocks, calls generation-specific PLL init, and installs the OF clock provider.
- Public helpers include `msm_dsi_phy_enable()`, `msm_dsi_phy_disable()`, `msm_dsi_phy_set_usecase()`, `msm_dsi_phy_set_continuous_clock()`, `msm_dsi_phy_pll_save_state()`, `msm_dsi_phy_pll_restore_state()`, and `msm_dsi_phy_snapshot()`.

## Control Flow

Timing calculation starts from bit clock and escape clock, rejects zero rates, derives UI-scaled values, interpolates between MIPI timing minima/maxima, and stores both per-lane timing fields and shared host timings such as `clk_pre`, `clk_post`, and `byte_intf_clk_div_2`. Probe obtains the matched PHY config, identifies the DSI instance by comparing the `dsi_phy` resource start against the config `io_start[]`, records LDO/CPHY DT mode flags, maps `dsi_phy`, `dsi_pll`, and optional lane/regulator resource windows, gets supplies, enables runtime PM and the `iface` PM clock, initializes PLL clocks, and registers `provided_clocks`.

`msm_dsi_phy_enable()` resumes runtime PM, enables regulators, dispatches to the matched `cfg->ops.enable()`, copies shared timings back to the caller, and restores saved PLL state for non-slave usecases because PHY reset can disturb PLL registers. Errors unwind in reverse order. Disable delegates to `cfg->ops.disable()`, disables supplies, and drops runtime PM. Snapshot records common, PLL, lane, and regulator windows, avoiding PLL reads unless `pll_on` is set.

## Dependencies

The file depends on Linux platform-device, runtime-PM, PM-clock, regulator, and OF matching APIs; MSM helpers such as `msm_ioremap_size()` and `msm_disp_snapshot_add_block()`; DSI host data types from `dsi.h`; and generation-specific `msm_dsi_phy_cfg` objects declared in `dsi_phy.h`. Register programming is delegated to the per-generation implementations.

## Integration Points

The DSI host stack calls the exported enable/disable/usecase/continuous-clock/PLL-state helpers through the PHY object created by this platform driver. Device tree compatibles select which per-generation implementation supplies PLL and enable ops. The OF clock provider exposes `DSI_BYTE_PLL_CLK` and `DSI_PIXEL_PLL_CLK` to DSI clock consumers. Runtime PM uses the `iface` clock added during probe.

## Risks

The timing formulas are sensitive to integer rounding and contain a v4 TODO noting that some calculations should be verified against downstream behavior. PHY ID detection assumes resource start addresses match static config tables. `msm_dsi_phy_enable()` only restores PLL state when a previous save marked `state_saved`, so call ordering matters across modeset and power transitions. Snapshot code depends on `pll_on` being accurate to avoid unsafe PLL register reads.

## Test/Build Signals

Build coverage should include all enabled `CONFIG_DRM_MSM_DSI_*_PHY` combinations so the DT match table and external cfg declarations stay consistent. Runtime signals include successful probe with named resources, valid OF clock-provider registration, DSI modeset enable/disable without regulator or runtime-PM imbalance, correct shared timing values delivered to the host, successful PLL restore after PHY reset, and debug snapshot collection without bus faults.
