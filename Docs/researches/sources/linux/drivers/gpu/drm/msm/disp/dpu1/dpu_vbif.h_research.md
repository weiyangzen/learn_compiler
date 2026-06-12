# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_vbif.h

## Purpose
`dpu_vbif.h` declares the parameter contracts and public functions for DPU VBIF configuration.

## Important APIs/Data Structures
`struct dpu_vbif_set_ot_params` carries XIN ID, pipe number, width, height, frame rate, read/write direction, and WFD flag for OT-limit selection. `struct dpu_vbif_set_memtype_params` exists for memory type use cases. `struct dpu_vbif_set_qos_params` carries XIN ID and realtime/non-realtime selection. Public entry points configure OT limits, QoS remaps, clear VBIF errors, initialize memory types, and optionally initialize debugfs.

## Control Flow
The header has no complex control flow. It defines plain data passed from DPU plane/performance setup into `dpu_vbif.c`, where hardware-specific VBIF operations are invoked.

## Dependencies
It forward-depends on `struct dpu_kms` and, for debugfs, `struct dentry` from Linux debugfs through implementation includes.

## Integration Points
The DPU KMS and plane/performance layers include this header to request bus policy updates. Hardware implementation details are hidden behind `dpu_hw_vbif` in the C file.

## Risks
The parameter structures do not encode units beyond field names, so callers must pass frame rate and dimensions consistently. `rd` and `is_wfd` materially change OT selection; incorrect flags can under-throttle or over-throttle the bus. The unused memtype parameter struct may mislead future readers because current initialization uses catalog data directly.

## Test/Build Signals
Compile success shows consumers agree on the parameter structure layout. Runtime validation comes from stable display, writeback/WFD throughput, no VBIF error logs, and traceable OT/QoS programming through `dpu_trace.h`.
