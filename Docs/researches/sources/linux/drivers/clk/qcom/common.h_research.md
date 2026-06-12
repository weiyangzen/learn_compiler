# Research: sources/linux/drivers/clk/qcom/common.h

## Purpose
This header defines the shared public contract for Qualcomm clock-controller drivers in this directory. It describes the main controller descriptor structures, PLL FSM bit definitions, parent-map format, and the common helper APIs implemented in `common.c`.

## Important APIs/data structures
- `struct qcom_icc_hws_data`: maps a clock entry to interconnect master/slave node IDs for ICC clock registration.
- `struct qcom_cc_driver_data`: optional per-driver extension bundle containing alpha PLL lists, always-on branch register offsets, DFS RCG metadata, and a driver-specific register-configuration hook.
- `struct qcom_cc_desc`: central descriptor passed into the shared probe code; it names the regmap config, regmap-backed clock array, resets, GDSCs, standalone `clk_hw` entries, ICC metadata, `use_rpm` policy, and optional driver data.
- `struct parent_map`: compact mapping between a logical source ID and the hardware configuration value written into mux fields.
- PLL FSM definitions such as `PLL_LOCK_COUNT_SHIFT`, `PLL_BIAS_COUNT_MASK`, `PLL_VOTE_FSM_ENA`, and `PLL_VOTE_FSM_RESET`.
- Extern declarations for the shared helpers: frequency lookup, parent-map lookup, board clock registration, regmap mapping, and common probe entry points.

## Control flow
- This file contains no executable logic. Its control-flow role is architectural: drivers populate `qcom_cc_desc` and optionally `qcom_cc_driver_data`, then hand them to `qcom_cc_probe()` or `qcom_cc_really_probe()`.
- Consumers of mux and RCG logic also use `parent_map` and the exported lookup helpers declared here.
- Board-root compatibility paths and PLL FSM configuration are exposed through function declarations so individual clock-controller sources can opt in as needed.

## Dependencies
- Forward declarations reference `platform_device`, `regmap`, `clk_regmap`, `clk_hw`, and frequency-table types defined elsewhere in the QCOM clock subsystem and generic kernel headers.
- The header expects bit-operation macros such as `BIT()` to be available through the includer’s header chain.

## Integration points
- Every QCOM clock-controller source that uses the shared probe stack includes this header.
- `struct qcom_cc_desc` is the primary handoff object between per-SoC clock descriptions and the generic implementation in `common.c`.
- `struct qcom_cc_driver_data` lets per-SoC drivers inject PLL setup, critical branch enabling, DFS registration, and extra register programming without forking the common probe path.

## Risks
- Because this header defines cross-file contracts, any field-layout change in `qcom_cc_desc` or `qcom_cc_driver_data` has wide blast radius across many drivers.
- Some types are only forward declared here; misuse can compile until link or deeper build stages reveal missing includes or incompatible definitions.
- The header exposes raw array pointers plus counts rather than stronger typed wrappers, so descriptor construction errors remain easy to make.

## Test/build signals
- Build-time signal: successful compilation of dependent QCOM clock drivers shows that the declarations and structure layouts still match their implementations.
- There is no runtime behavior directly attached to this header; runtime evidence comes indirectly from drivers that populate these structures and call the declared helpers.
- No tests are embedded here; regression detection is primarily compile/link success and probe success of the many drivers built on this interface.
