# Research: sources/linux/drivers/media/platform/qcom/iris/iris_vpu2.c

## Purpose
This file defines VPU2 operations for Gen1-style platforms and provides the VPU2-specific frequency calculation used by power scaling.

## Important APIs/data structures
The main function is `iris_vpu2_calc_freq()`. The exported operation table is `iris_vpu2_ops`, wiring common VPU power/controller helpers plus `calc_freq` and `set_hwmode`.

## Control flow
Frequency calculation derives MBPF and MBPS from source format/crop and `DEFAULT_FPS`, computes VPP cycles from `mb_cycles_vpp` with overhead, computes VSP cycles from `mb_cycles_vsp` plus input data-size overhead, and returns the larger value. Runtime power code calls this through `vpu_ops->calc_freq`.

## Dependencies
It depends on Linux bits/iopoll/reset headers, `iris_instance.h`, `iris_vpu_common.h`, and VPU register defines. Common power helpers are provided outside this file.

## Integration points
`iris_platform_gen1.c` assigns `iris_vpu2_ops` to SM8250 and SC7280 platform data. `iris_power.c` uses the calc callback during qbuf/stream-on scaling.

## Risks
The calculation uses `DEFAULT_FPS` rather than per-encoder frame-rate fields. Data-size overhead depends on the largest currently queued source buffer, so early votes may be low before representative data is queued.

## Test/build signals
Runtime signals include successful Gen1 power-on/off, OPP scaling while queueing buffers, and stable decode/encode at high bitrates and resolutions.
