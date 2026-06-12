# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/bounding_boxes/dcn42_soc_bb.h

## Purpose

`dcn42_soc_bb.h` provides static DML2 SOC bounding-box and IP capability data for DCN 4.2. It supplies default clock tables, QoS derates, power-management latencies, memory/mcache properties, and maximum display IP caps used to initialize DML2.1 for DCN42.

## Important APIs/Data Structures

- `dml_dcn42_variant_a_soc_qos_params` defines DCN3-style QoS derates, writeback latency, urgent latency, round-trip latency, and out-of-order return bytes.
- `dml2_socbb_dcn42` is the default DCN42 SOC bounding box with one-value clock tables, LPDDR5/LPCAMM2 memory configuration, QoS parameters, power-management parameters, vmin display clock limit, reference clocks, VM page sizes, bus widths, MALL and mcache data, and FCLK/UCLK limit.
- `dcn42_ddr5_power_management_parameters` overrides power-management latency values for DDR5.
- `dml2_dcn42_max_ip_caps` defines maximum pipes, OTGs, DSC units, DP2.0/HDMI output counts, buffer sizes, flip timing, SubVP margins, active DET fill delay, and FAMS2 timing constants.

## Control Flow

This header has no executable control flow. It provides static initializer data protected by an include guard. DML initialization code selects or copies these constants through SOC/IP translation paths outside this file.

## Dependencies

The file includes `dml_top_soc_parameter_types.h` and depends on DML2 SOC, QoS, power-management, clock-table, and IP capability struct definitions plus enum values such as `dml2_qos_param_type_dcn3`.

## Integration Points

The data integrates with `dml21_populate_dml_init_params()` through the SOC/IP translator path when DCN42 native bounding-box construction is used. DML2 mode support and programming consume these values to decide bandwidth, latency, pstate, stutter, SubVP, FAMS2, mcache, and display-clock feasibility.

## Risks

The file is data-only but highly sensitive. Incorrect clock units, derate percentages, memory channel geometry, VM page sizes, or latency values can cause DML to accept unsupported modes or reject valid ones.

`dml2_socbb_dcn42` uses single-entry clock tables for many clocks. If runtime code expects multiple DPM states for DCN42, these defaults must be replaced or expanded by native translation.

DDR5 power-management parameters are non-static global data in this header. Including it in multiple C files without care can create multiple definitions unless the build only includes it in a controlled way.

## Test/Build Signals

Build signals include successful inclusion without duplicate symbol errors and correct resolution of all DML2 SOC/IP types. Behavioral signals include DML initialization for DCN 4.2, mode support results matching expected DCN42 clock and memory limits, pstate/stutter behavior matching LPDDR5 and DDR5 latency variants, and mcache programming constrained by the declared mcache size/count/line size.
