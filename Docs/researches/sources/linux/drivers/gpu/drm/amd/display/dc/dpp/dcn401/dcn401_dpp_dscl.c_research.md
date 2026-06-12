# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn401/dcn401_dpp_dscl.c

## Purpose
This file implements DCN4.01 DSCL manual scaler programming, including line-buffer setup, scaler mode selection, coefficient RAM programming, ratio/init programming, EASF configuration, iSHARP configuration, and DSCL memory power handling. It is the main DCN4.01 scaler implementation behind the `dpp_set_scaler` vtable hook.

## Important APIs and Data Structures
- Public API is `dpp401_dscl_set_scaler_manual_scale`.
- Important internal helpers include `dpp401_dscl_get_dscl_mode`, `dpp401_power_on_dscl`, `dpp401_dscl_set_lb`, `dpp401_dscl_get_filter_coeffs_64p`, `dpp401_dscl_set_scaler_filter`, `dpp401_dscl_set_scl_filter`, `dpp401_dscl_find_lb_memory_config`, `dpp401_dscl_set_manual_ratio_init`, `dpp401_dscl_set_recout`, `dpp401_dscl_program_easf`, `dpp401_dscl_disable_easf`, `dpp401_dscl_set_isharp_filter`, and `dpp401_dscl_program_isharp`.
- Uses `struct scaler_data` and its `dscl_prog_data` substructure for SPL, EASF, iSHARP, filters, ratios, taps, recout, and MPC size data.
- Uses cached filter pointers and cached `struct scaler_data` in `struct dcn401_dpp` to skip redundant programming.

## Control Flow
- The scaler entry point returns early when the incoming scaler data matches the cached data. If only iSHARP sharpness changed, it updates the 1D LUT and may return after cache reconciliation.
- DSCL mode is derived from pixel format, ratios, debug force-scaling state, and fixed/float processing capability; SPL can override mode and register-ready programming values.
- The function powers DSCL memory if needed, disables autocal, clears boundary mode, programs recout and MPC size, writes DSCL mode, and exits early for full DSCL bypass.
- For active DSCL, it selects a line-buffer memory config by testing progressively larger configs, programs LB format and max partitions, handles 444 bypass as a special path, programs black offsets, ratios/inits, taps, iSHARP, scaler coefficients, and optional EASF.
- Coefficient RAM programming writes even/odd tap pairs for 64 phases and toggles coefficient RAM selection when filters change or blur/scale coefficients require refresh.

## Dependencies
- Includes `dm_services.h`, `core_types.h`, `reg_helper.h`, `dcn401/dcn401_dpp.h`, and `basics/conversion.h`.
- Depends on fixed-point helpers, filter coefficient providers such as `get_filter_8tap_64p`, and many DCN4.01 DSCL/EASF/iSHARP register fields.
- Uses DC config/debug flags including `use_spl`, `disable_spl`, `prefer_easf`, `always_scale`, `use_max_lb`, `enable_mem_low_power.bits.dscl`, and caps such as `ips_v2_support`.

## Integration Points
- Assigned as `.dpp_set_scaler` by `dcn401_dpp.c` and reused by DCN4.2.
- Consumes SPL precomputed scaler programming data when enabled, otherwise calculates ratios and filter pointers locally.
- Coordinates with line-buffer partition caps from `dpp401_dpp.c` via `dpp->base.caps->dscl_calc_lb_num_partitions`.
- EASF/iSHARP programming integrates with scaler coefficient RAM, so blur/scale coefficient updates can force WB scaler coefficient reprogramming.

## Risks
- The `memcmp` cache check over `struct scaler_data` can be sensitive to padding or uninitialized fields.
- Line-buffer memory config selection asserts if no config supports requested taps/ratios; bad tap calculation upstream can surface here.
- Coefficient RAM toggling is shared between scaler and blur/scale coefficients, making ordering critical.
- Low-power memory handling differs for IPS v2 and non-IPS paths and can create wake/sleep race regressions.
- EASF and iSHARP register programming has many parameter fields; SPL data contract changes must update this file in lockstep.

## Test and Build Signals
- Build signals include availability of all DSCL, EASF, and iSHARP register fields and filter helper declarations.
- Runtime coverage should include identity scaling, 444 scaling, 420 luma/chroma bypass modes, SPL on/off, EASF preferred/not preferred, iSHARP disabled/enabled, sharpness-only updates, and DSCL low-power transitions.
- Useful readbacks include `SCL_MODE`, coefficient RAM current select, LB memory control, EASF enable fields, iSHARP mode, and DSCL memory power state.
