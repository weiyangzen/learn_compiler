# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/hdp_v4_0.h

## Purpose
This header publishes the HDP v4 function table and RAS descriptor to AMDGPU generation setup code. It is the public interface for the implementation in `hdp_v4_0.c`.

## Important APIs/Data Structures
The file declares `hdp_v4_0_funcs` as a `const struct amdgpu_hdp_funcs` and `hdp_v4_0_ras` as a `struct amdgpu_hdp_ras`. It includes `soc15_common.h`, which supplies common SOC15 type and register helper context used by HDP generation code.

## Control Flow
There is no executable control flow. The include guard wraps declarations that are later assigned into `adev->hdp.funcs` and `adev->hdp.ras`.

## Dependencies
The header depends on SOC15 common definitions and AMDGPU core type visibility for HDP function/RAS structures. Consumers also need the full AMDGPU device definitions to call the function table.

## Integration Points
GMC v9 setup binds `hdp_v4_0_ras` for HDP RAS support, and ASIC-specific code can assign `hdp_v4_0_funcs` to the device HDP function pointer. The function table then participates in HDP flush, invalidate, init, and clock-gating flows.

## Risks
The main risk is stale declarations if the implementation changes exported symbol names or RAS type shape. Because the RAS object is non-const, shared mutation or incorrect external assumptions could affect RAS registration.

## Test/Build Signals
Compilation of includers and link resolution of `hdp_v4_0_funcs` and `hdp_v4_0_ras` are the key build signals. Runtime validation is through HDP init and RAS query/reset paths on HDP v4 hardware.
