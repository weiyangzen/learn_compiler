# Research: sources/linux/drivers/clk/qcom/common.c

## Purpose
This file is the shared support layer for Qualcomm clock-controller drivers. It centralizes frequency-table search helpers, regmap mapping, PLL FSM setup, board-clock compatibility registration, reset/GDSC/ICC registration, runtime PM handling, and the common probe sequence used by most QCOM clock controller drivers.

## Important APIs/data structures
- `struct qcom_cc`: private probe-time aggregate holding the reset controller, registered clock array, and attached PM domains.
- `qcom_find_freq()`, `qcom_find_freq_multi()`, `qcom_find_freq_floor()`: generic frequency-table selection helpers used by multiple QCOM clock types.
- `qcom_find_src_index()` and `qcom_find_cfg_index()`: parent-map lookup helpers for mux and RCG code.
- `qcom_cc_map()`: maps the MMIO resource and builds a regmap using the caller’s `qcom_cc_desc`.
- `qcom_pll_set_fsm_mode()`: helper for programming PLL FSM bias/lock counts and enabling vote-based FSM mode.
- `_qcom_cc_register_board_clk()`, `qcom_cc_register_board_clk()`, `qcom_cc_register_sleep_clk()`: compatibility helpers that synthesize fixed-rate and fixed-factor root clocks when DT does not provide them.
- `qcom_cc_really_probe()`: shared controller bring-up path that wires resets, GDSCs, DFS RCGs, regular regmap clocks, clock-hw providers, and ICC clock links.

## Control flow
- Utility helpers are pure lookups or small register programming routines and are exported for reuse by other QCOM clock drivers.
- `qcom_cc_really_probe()` is the main orchestration entry:
- It allocates `struct qcom_cc`, attaches power domains, and conditionally enables runtime PM when the descriptor requests `use_rpm`.
- If `driver_data` is present, it configures alpha PLLs and force-enables selected critical branch CBCRs, then runs any driver-specific register hook.
- It initializes and registers the reset controller from `desc->resets`.
- If GDSCs are supplied, it allocates a `gdsc_desc`, registers the power domains, and installs an auto-unregister cleanup action.
- If DFS RCG metadata exists, it registers DFS helpers.
- It records the regmap clock array, drops any `protected-clocks` entries from the export list, registers explicit `clk_hw` items first, then registers all regmap-backed clocks.
- Finally it publishes the OF clock provider and, when configured, registers interconnect-backed clocks through `qcom_cc_icc_register()`.
- `qcom_cc_probe()` and `qcom_cc_probe_by_index()` are thin wrappers that create the regmap and then delegate to `qcom_cc_really_probe()`.

## Dependencies
- Linux regmap, common clock framework, reset controller, PM runtime, OF helpers, and interconnect clock support.
- QCOM-local subsystems included through `common.h`, `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `reset.h`, and `gdsc.h`.
- Device tree conventions including `/clocks` compatibility fallbacks and `protected-clocks`.

## Integration points
- Almost every modern `drivers/clk/qcom/*.c` controller uses `qcom_cc_probe()` or `qcom_cc_really_probe()` with a populated `qcom_cc_desc`.
- The board-clock helpers bridge older DT layouts to the parent names expected by new clock drivers.
- ICC support converts selected clock entries into interconnect clock registrations using IDs supplied in `qcom_cc_desc.icc_hws`.
- Runtime PM integration is controlled by `desc->use_rpm`, letting clock drivers opt into RPM-managed power sequencing without duplicating probe code.

## Risks
- `qcom_cc_really_probe()` assumes the descriptor’s arrays are internally consistent; bad `clk_id`, `num_*`, or null entries can break registration deep into probe.
- Protected-clock filtering simply nulls entries in the exported array; consumers that still reference those indices will observe absent clocks.
- The compatibility root-clock registration path manufactures clocks when `/clocks` nodes are missing, which can hide DT integration problems or diverge from real firmware topology.
- Driver-specific hooks in `driver_data` run inside the shared probe path, so mistakes there can destabilize otherwise-generic controller setup.

## Test/build signals
- Build-time signal: exported symbols from this file are foundational for the rest of the QCOM clock subsystem, so successful linkage by multiple controller drivers is a strong integration signal.
- Runtime signal: most failures surface as probe errors from reset, GDSC, PM runtime, DFS, clock registration, or ICC registration steps.
- No direct tests are included; validation is indirect through successful probe of dependent clock-controller drivers and correct operation of reset, GDSC, and clock-provider interfaces.
