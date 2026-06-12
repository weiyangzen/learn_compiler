# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_vbif.h

## Purpose
`dpu_hw_vbif.h` declares the DPU VBIF hardware interface used to manage memory-interface transaction limits, halt state, QoS remaps, memory types, errors, and write gather.

## Important APIs/Data Structures
`struct dpu_hw_vbif_ops` contains callbacks for limit get/set, halt get/set, QoS remap, memory type, error clear/report, and write-gather enable. `struct dpu_hw_vbif` stores a register map, `struct dpu_vbif_cfg` catalog pointer, and ops table. `dpu_hw_vbif_init()` constructs a wrapper from a catalog entry and mapped VBIF address.

## Control Flow
The header defines no executable flow. Optional operations, especially `set_qos_remap`, depend on catalog feature bits in the implementation.

## Dependencies
It includes DPU catalog, MDSS common definitions, and shared utility types for register maps.

## Integration Points
KMS owns the initialized VBIF wrapper. Plane QoS and OT setup paths reach VBIF through `dpu_vbif` helper code, which calls the ops declared here.

## Risks
Callers must handle optional `set_qos_remap` support. The wrapper does not embed `struct dpu_hw_blk`, unlike many other block wrappers, so generic block conversion patterns do not apply.

## Test/Build Signals
Compile signals include KMS and VBIF helper users resolving this interface. Runtime signals include successful memory type initialization, OT limit programming, QoS remapping, and error-mask clearing.
