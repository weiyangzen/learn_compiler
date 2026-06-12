# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/bounding_boxes/dcn4_soc_bb.h

## Purpose

`dcn4_soc_bb.h` provides static DML2 SOC bounding-box and IP capability data for DCN 4.01. It defines DCN4x QoS parameters, clock tables, memory geometry, power-management latencies, MALL/mcache characteristics, and maximum IP capabilities used by DML2.1.

## Important APIs/Data Structures

- `dml_dcn4_variant_a_soc_qos_params` defines DCN4x QoS derates and detailed fabric/UMC latency parameters, including per-UCLK DPM data.
- `dml2_socbb_dcn401` is the DCN4.01 SOC bounding box with clock tables for UCLK/FCLK/DCFCLK/DISPCLK/DPPCLK/DTBCLK/PHY/SOC/DSC clocks, DRAM configuration, QoS parameters, power-management latency, vmin limits, reference clocks, MALL allocation, bus widths, VM page sizes, mcache data, and FCLK/UCLK constraints.
- `dml2_dcn401_max_ip_caps` defines max pipes, OTGs, DSC units, DP2.0/HDMI output counts, ROB/return/compression buffer sizing, cursor buffer, flip limits, SubVP/FAMS2 timing, and active DET fill delay.

## Control Flow

This header has no runtime control flow. It exposes static constant initializer data under an include guard.

## Dependencies

It includes `dml_top_soc_parameter_types.h` and depends on DML2 SOC/QoS/IP-capability types and enum values such as `dml2_qos_param_type_dcn4x`. Consumers depend on these symbols being visible in the translation unit that constructs DML initialization parameters.

## Integration Points

The DCN4.01 SOC and IP constants are used through the native SOC/IP translation path for DML21 initialization. DML mode support uses the data to calculate memory bandwidth, fabric/DCFCLK constraints, pstate blackout behavior, stutter, SubVP, FAMS2 timing, buffer limits, and mcache constraints.

## Risks

The file encodes hardware policy as constants. Unit mistakes between kHz, MHz, bytes, cycles, and microseconds directly alter mode validation behavior.

The per-UCLK DPM QoS table has many similar entries. A wrong value in one state can affect only certain clock points, making regressions difficult to spot without state-specific tests.

MALL allocation and VM page-size defaults are part of the bounding box. If platform firmware or silicon variants differ, using these defaults can misrepresent available memory/cache behavior.

## Test/Build Signals

Build signals include successful inclusion and no missing DML2 type definitions. Behavioral signals should validate DCN4.01 initialization, expected max IP caps, mode support around clock/bandwidth limits, pstate blackout and stutter calculations, and FAMS2/SubVP scheduling against the declared timing constants.
