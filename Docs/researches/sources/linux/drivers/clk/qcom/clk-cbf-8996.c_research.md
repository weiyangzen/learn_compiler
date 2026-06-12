# Research: sources/linux/drivers/clk/qcom/clk-cbf-8996.c

## Purpose
- Implements the MSM8996 CPU Bus Fabric clock driver, including its dedicated PLL, post-divider, parent mux, OF clock provider, and optional interconnect clock registration.
- Handles the special threshold-based parent switching required to keep the fabric clock inside voltage-safe limits during rate changes.

## Important APIs/Data Structures
- `cbf_pll` is a `struct clk_alpha_pll` configured as a Huayra APSS PLL using `clk_alpha_pll_hwfsm_ops`.
- `cbf_pll_postdiv` is a fixed-factor `/2` or `/4` divider, depending on SoC compatibility.
- `struct clk_cbf_8996_mux` wraps the CBF parent mux register plus a rate-change notifier and embedded `clk_regmap`.
- `clk_cbf_8996_mux_determine_rate()` chooses between PLL and post-divider around `DIV_THRESHOLD`.
- `cbf_clk_notifier_cb()` pre-switches the mux during downward rate changes to avoid transient overclocking.

## Control Flow
- Probe maps MMIO, creates a regmap, temporarily selects a safe GPLL0-derived clock, programs the always-on auto clock source, configures the PLL, waits for lock, enables automatic clock selection, then switches the mux onto the primary PLL path.
- Compatibility with `qcom,msm8996pro-cbf` adjusts post-divider programming from `/2` to `/4`.
- The driver registers the helper fixed-factor clock, the regmap-backed PLL and mux clocks, then registers a notifier and OF clock provider.
- If interconnect support is enabled, probe also registers the CBF clock as an ICC clock provider node.

## Dependencies
- Depends on alpha PLL support from `clk-alpha-pll.h` and regmap registration helpers from `clk-regmap.h`.
- Uses OF/platform/regmap infrastructure and, optionally, interconnect clock/provider APIs.
- Consumes DT binding constants from `dt-bindings/interconnect/qcom,msm8996-cbf.h`.

## Integration Points
- Exposes the final mux clock to device tree via `devm_of_clk_add_hw_provider()`.
- Integrates with the interconnect framework so CBF bandwidth scaling can drive the clock when `CONFIG_INTERCONNECT` is enabled.
- Relies on the shared alpha PLL library for hardware programming and on CCF notifiers to make threshold crossings safe.

## Risks
- The driver depends on carefully ordered safe-source switching before PLL reconfiguration; removing the delay/order could briefly clock the fabric at the wrong rate.
- The notifier only addresses specific threshold transitions, so wrong threshold values would cause transient overvolting or unnecessary parent switching.
- Static clock objects are global and singleton-style, which matches the hardware but means probe assumptions are not re-entrant.

## Test/Build Signals
- Build signals include `postcore_initcall()` registration, OF match table coverage for both compatible strings, and optional `CONFIG_INTERCONNECT` compilation branches.
- Runtime success indicators are probe completion, valid OF clock provider registration, and absence of notifier-related glitches when the CBF rate crosses `600 MHz`.
- No dedicated tests exist; validation is integration-level with CPU/interconnect consumers on MSM8996.
