# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_clk_mgr.h

## Purpose

This header declares the DCN 3.5 display clock manager interface and the small DCN35-specific state extensions layered on top of `clk_mgr_internal`. It is the public contract used by the AMD display core to construct, initialize, update, compare, and destroy the DCN35 clock manager, and to coordinate SMU-backed watermark memory.

## Important APIs and Data Structures

- `NUM_CLOCK_SOURCES` fixes the local spread-spectrum table width at five clock sources.
- `struct dcn35_smu_watermark_set` stores a CPU pointer to `struct dcn35_watermarks` plus its GPU/MC address in `union large_integer`, allowing the clock manager to pass a watermark table location to firmware.
- `struct dcn35_ss_info_table` stores a divider and per-clock-source spread-spectrum percentages.
- `struct clk_mgr_dcn35` embeds `struct clk_mgr_internal base` and adds the DCN35 SMU watermark set.
- Public functions include `dcn35_init_clocks`, `dcn35_update_clocks`, `dcn35_are_clock_states_equal`, `dcn35_clk_mgr_construct`, `dcn351_clk_mgr_construct`, `dcn35_clk_mgr_destroy`, and `dcn35_disable_otg_wa`.

## Control Flow

The header itself contains no executable control flow, but it defines the call surface expected by the display core. Construction initializes the embedded internal clock manager and links it to SMU and DCCG services. Initialization populates boot/current clock state, update applies a requested `dc_state` clock plan, equality checks decide whether clock states changed, and destroy releases clock-manager resources. `dcn35_disable_otg_wa` is exposed as a workaround hook that other DCN generations can reuse during display clock transitions.

## Dependencies

The header depends on `clk_mgr_internal.h` for `struct clk_mgr_internal`, `struct clk_mgr`, `struct dc_clocks`, `struct dc_context`, `struct dc_state`, `struct pp_smu_funcs`, `struct dccg`, and `union large_integer`. It forward declares `struct dcn35_watermarks` to avoid pulling in the SMU table layout from `dcn35_smu.h`.

## Integration Points

`struct clk_mgr_dcn35` is intended to be embedded in the display resource pool's clock-manager object. The `construct` functions connect this object to the display context, SMU function table, and DCCG. The watermark set links clock-manager bandwidth/watermark calculations to SMU table transfer helpers implemented in the DCN35 SMU code. The public update/init/destroy functions are consumed through clock-manager function tables elsewhere in the DC driver.

## Risks

The watermark pointer is only forward declared here, so ABI expectations must stay synchronized with the SMU table definition used by the C implementation. `NUM_CLOCK_SOURCES` is a fixed compile-time assumption; adding or removing clock sources requires coordinated changes to spread-spectrum handling. DCN35 and DCN351 share the same object type but have separate constructors, so variant-specific initialization can diverge if not kept intentionally aligned.

## Test and Build Signals

This header should compile anywhere `clk_mgr_internal.h` supplies the required base types. Useful validation signals are successful AMD display driver builds with DCN35 enabled, constructor/destructor coverage during display resource creation and teardown, and runtime traces showing `init_clocks` and `update_clocks` applying SMU/DCCG state without watermark table allocation failures.
