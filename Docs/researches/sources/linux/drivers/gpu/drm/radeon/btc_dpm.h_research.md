# Research: sources/linux/drivers/gpu/drm/radeon/btc_dpm.h

## Purpose

`btc_dpm.h` is the public BTC dynamic power management interface for the Radeon driver subset covered by these files. It defines BTC-specific defaults, exports the valid SCLK table, and declares helper functions implemented in `btc_dpm.c` for clock/voltage policy, register-sequence programming, SMC reset/status, ARB register capture, and UVD notification.

The header is a bridge between BTC-specific code and nearby RV770/Evergreen-style DPM infrastructure: it includes `radeon.h` for core device and power-management types and `rv770_dpm.h` for RV770 power-level structures.

## Important APIs/Data Structures

- `BTC_RLP_UVD_DFLT`, `BTC_RMP_UVD_DFLT`, `BTC_LHP_UVD_DFLT`, and `BTC_LMP_UVD_DFLT` define UVD-specific activity threshold defaults used when the DPM state targets video decode workloads.
- `BARTS_MGCGCGTSSMCTRL_DFLT`, `TURKS_MGCGCGTSSMCTRL_DFLT`, and `CAICOS_MGCGCGTSSMCTRL_DFLT` provide family-specific default MCG/CG/TSSM control values.
- `BTC_CGULVPARAMETER_DFLT` and `BTC_CGULVCONTROL_DFLT` are ULV register defaults written during ULV SMC-state population.
- `extern u32 btc_valid_sclk[40]` exposes the BTC valid SCLK whitelist defined in `btc_dpm.c`.
- `btc_program_mgcg_hw_sequence()` exposes the table-driven register programming primitive for BTC clock-gating sequences.
- `btc_skip_blacklist_clocks()`, `btc_adjust_clock_combinations()`, `btc_apply_voltage_dependency_rules()`, `btc_get_max_clock_from_voltage_dependency_table()`, and `btc_apply_voltage_delta_rules()` expose reusable clock/voltage adjustment helpers.
- `btc_dpm_enabled()`, `btc_reset_to_default()`, and `btc_notify_uvd_to_smc()` expose SMC state checks and notifications.

## Control Flow

- Consumers include this header before calling BTC DPM helpers from setup, enable, power-state transition, debug, or shared Evergreen/RV770 policy code.
- During initialization, `btc_valid_sclk` can be installed into dynamic DPM state so requested engine clocks are rounded to BTC-supported values.
- Before uploading or switching a state, callers can adjust clock combinations, skip known-bad clock pairs, and apply voltage dependency or voltage delta rules through the declared helpers.
- During hardware setup, callers can capture ARB registers with `btc_read_arb_registers()` and program clock-gating sequences with `btc_program_mgcg_hw_sequence()`.
- During UVD state changes, `btc_notify_uvd_to_smc()` communicates whether the next state is video-decode-oriented.

## Dependencies

- `radeon.h` supplies `struct radeon_device`, `struct radeon_ps`, `struct radeon_clock_voltage_dependency_table`, and `struct radeon_clock_and_voltage_limits`.
- `rv770_dpm.h` supplies `struct rv7xx_pl`, which is used by `btc_adjust_clock_combinations()`.
- The header depends on kernel fixed-width types such as `u32`, `u16`, and `bool` through the included Radeon headers.
- The declarations are implemented by `btc_dpm.c`; register offsets and bitfield helpers used by those implementations are supplied by `btcd.h`.

## Integration Points

- The exported helpers are integration points between BTC-specific DPM policy and the broader Radeon DPM stack. They operate on the shared `rdev->pm.dpm.dyn_state` data model rather than on private opaque BTC-only objects.
- UVD integration is explicit through `btc_notify_uvd_to_smc()`, which lets state-selection code reflect UVD activity in SMC-visible state.
- Clock/voltage rule helpers are suitable for reuse by other ASIC-family code that shares the same dependency-table and `rv7xx_pl` structures.
- The include guard `__BTC_DPM_H__` protects repeated inclusion across Radeon source files.

## Risks

- This header exposes mutable global data via `extern u32 btc_valid_sclk[40]`; callers are expected to treat it as a table of constants even though the type is not `const`.
- Helper declarations accept raw pointers for clocks, voltages, and tables. Implementations handle some null cases, but the API contract is not fully encoded in types.
- Family-specific default constants are raw register values. Incorrect reuse on a mismatched family would be hard to diagnose from the header alone.
- The header does not declare all public-looking functions in `btc_dpm.c`; some entry points may be declared elsewhere through Radeon ASIC tables, so this file should not be treated as the complete BTC DPM API.

## Test/Build Signals

- Build signal: any source including this header must already have the Radeon and RV770 DPM type definitions available through the included headers.
- Link signal: references to `btc_valid_sclk` and the declared functions should resolve to `btc_dpm.c`.
- Runtime signal: correct use is reflected by valid SCLK rounding, voltage dependency enforcement, SMC UVD notifications, and successful SMC reset/status operations during BTC DPM enable and transitions.
- Review signal: changes to constants in this header should be checked against the `btc_dpm.c` paths that write ULV defaults, UVD thresholds, and family-specific clock-gating control values.
