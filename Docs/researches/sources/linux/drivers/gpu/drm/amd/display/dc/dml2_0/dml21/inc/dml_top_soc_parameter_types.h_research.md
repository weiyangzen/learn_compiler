# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top_soc_parameter_types.h

## Purpose

This header defines the public SoC and IP capability model used by DML2.1. It describes clock tables, DRAM parameters, QoS latency/derate parameters, power-management blackout and stutter timings, Vmin limits, DCHUB/return bus characteristics, MALL/MCache characteristics, and display IP block counts/capabilities.

## Important APIs/data structures

- `DML_MAX_CLK_TABLE_SIZE` bounds all per-DPM clock and latency arrays at 20 entries.
- `struct dml2_soc_derate_values` and `struct dml2_soc_derates` model bandwidth derates across active, MALL prefetch, and idle states.
- `struct dml2_dcn32x_soc_qos_params`, `struct dml2_dcn4_uclk_dpm_dependent_qos_params`, and `struct dml2_dcn4x_soc_qos_params` describe DCN generation-specific QoS timing. DCN4 adds per-UCLK-DPM urgent ramp, trip-to-memory, meta trip, and urgent/non-urgent latency values.
- `struct dml2_soc_qos_parameters` wraps derates, writeback latency scaling, a DCN3/DCN4 union, and a `qos_type` discriminator.
- `struct dml2_soc_power_management_parameters` captures DRAM/FCLK/PPT/temp-read blackout times, stutter enter/exit timing, Z8 timing, G6 temp-read table, and type-B blackout times.
- `struct dml2_clk_table`, `struct dml2_dram_params`, and `struct dml2_soc_state_table` describe clock DPM tables and DRAM organization.
- `struct dml2_soc_bb` is the main SoC bounding box, combining clock table, QoS, power management, Vmin, bandwidth targets, reference clocks, MALL/MCache sizes, VM page table limits, downspread, DFS, memory word size, and max FCLK for UCLK DPM.
- `struct dml2_ip_capabilities` describes display IP counts and limits: pipes, OTGs, DSC, DP2/HDMI FRL outputs, writeback, buffers, host VM mode, MRQ presence, SubVP delay knobs, p-state allow delays, and FAMS2 timing parameters.

## Control flow

The header has no executable control flow, but `dml2_core_dcn4.c` actively consumes its structures. During `core_dcn4_initialize()` and `core_dcn42_initialize()`, the implementation copies the input `dml2_soc_bb` into the internal mode library, patches internal IP parameters from `dml2_ip_capabilities`, copies final IP capabilities into the mode library, and optionally patches `dml2_ip_capabilities` from an explicit IP bounding box. During mode programming, `lookup_uclk_dpm_index_by_freq()` scans `soc_bb->clk_table.uclk` to map an active UCLK frequency to a DPM index used by calculation helpers.

## Dependencies

The header includes `dml2_external_lib_deps.h` for `bool` and basic types. It is included by `dml_top_types.h` and interpreted by the DCN4 core implementation. Its DCN4 QoS fields align with DCN4-specific calculation paths in `dml2_core_dcn4.c`.

## Integration points

- `dml2_initialize_instance_in_out` in `dml_top_types.h` carries `dml2_soc_bb` and `dml2_ip_capabilities` into initialization.
- `core_dcn4_initialize()` and `core_dcn42_initialize()` use `dml2_ip_capabilities` to override base internal IP caps and store the SoC bounding box.
- Mode support and programming consume clock, QoS, and power-management fields indirectly through the internal mode library.
- `dml2_display_cfg_programming.informative` exposes many derived QoS and power-management values based on this SoC input model.

## Risks

- `DML_MAX_CLK_TABLE_SIZE` bounds both clocks and per-UCLK QoS arrays; mismatched `num_clk_values` or uninitialized entries can select the wrong latency row.
- `qos_type` must match the populated union member. Using DCN4 calculation with DCN3 QoS data, or the reverse, can produce invalid latency and bandwidth results.
- Power-management blackout values drive p-state support decisions. Incorrect units or stale values can make unsupported transitions appear safe.
- IP capability patching in the DCN4 implementation mutates the caller-provided `ip_caps` when explicit IP params are supplied, so callers must not assume that object remains unchanged.
- Some capability fields are generation-specific, such as MRQ and FAMS2 parameters; defaulting them to zero can be either intentional disablement or accidental under-budgeting.

## Test/build signals

- Build signal: initialization code should compile with both DCN4 and DCN42 paths and copy these structures without incomplete type errors.
- Initialization signal: base IP caps patched by `dml2_ip_capabilities` should preserve requested pipe/OTG/DSC/output counts and buffer sizes.
- Mode-support signal: changing UCLK/FCLK/DCFCLK tables and QoS latency rows should affect reported support and derived bandwidth/clock requirements.
- Boundary signal: tests should cover empty/minimal clock tables, maximum 20-entry tables, and exact UCLK frequency matching in programming.
