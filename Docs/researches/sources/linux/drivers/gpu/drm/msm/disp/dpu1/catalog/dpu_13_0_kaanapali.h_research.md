# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_13_0_kaanapali.h

## Purpose
`dpu_13_0_kaanapali.h` provides the Kaanapali DPU catalog for MDSS version 13.0. It describes the display hardware topology, feature flags, compression/capture blocks, interface wiring, and performance constraints for a newer generation DPU.

## Important APIs and Data Structures
The exported object is `dpu_kaanapali_cfg`. It uses `kaanapali_dpu_caps`, `kaanapali_mdp`, six CTLs, ten SSPPs, eight LMs, four DSPPs, twelve pingpong blocks, six 3D merge blocks, eight DSC entries, one WB block, four CWB blocks, four INTF entries, `sm8650_vbif`, `dpu_cdm_13_x`, and `kaanapali_perf_data`.

## Control Flow
This header has no functions. The catalog consumer selects `dpu_kaanapali_cfg` based on the platform and then drives initialization and atomic resource allocation from the count/pointer pairs. The active control path relies on the declared CTL, SSPP, LM, pingpong, merge, DSC, CWB, WB, and INTF relationships to build legal display pipelines.

## Dependencies
It depends on the DPU catalog type system, common block ID enums, shared sub-block descriptors, IRQ index macros, controller IDs, QoS LUT tables, writeback format data, `sm8650_vbif`, and the newer `dpu_cdm_13_x` CDM descriptor.

## Integration Points
Kaanapali integrates a high-end composition topology like SM8750 but moves the CDM integration point to `dpu_cdm_13_x`. It exposes source split, dim layer, idle power collapse, 3D merge, eight DSC slots, CWB, and WB. The four interfaces connect to DSI/DP encoder paths and the IRQ mappings connect the data to the DPU interrupt framework.

## Risks
The MDSS 13 catalog must remain compatible with generic DPU code that may have been shaped by MDSS 5/6/10/12 topologies. A wrong CDM descriptor, VBIF reuse, or perf value could cause subtle format-conversion or bandwidth problems. Large counts again increase risk around block ordering, pairings, and interrupt indices.

## Test and Build Signals
Build signals include clean catalog inclusion and successful resolution of `dpu_cdm_13_x`. Runtime signals include Kaanapali probe, multiple concurrent plane allocation, DSC and CWB coverage, DP/DSI modeset, correct CTL/INTF IRQ behavior, and perf votes around `max_bw_high = 30200000`.
