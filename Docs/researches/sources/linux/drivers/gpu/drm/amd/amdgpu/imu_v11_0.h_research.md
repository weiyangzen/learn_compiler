# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0.h

## Purpose

This header exposes the GFX11 IMU callback table to AMDGPU code that wires GFX IP implementations together.

## Important APIs/data structures

The only declaration is `extern const struct amdgpu_imu_funcs gfx_v11_0_imu_funcs;`. The callback table is implemented in `imu_v11_0.c`.

## Control flow

The header has no runtime flow. Its exported symbol is consumed by GFX setup code, which later invokes IMU firmware, setup, start, and RLC RAM callbacks through the function table.

## Dependencies

Consumers need the `struct amdgpu_imu_funcs` type from `amdgpu_imu.h` or related common headers. The include guard prevents duplicate declarations.

## Integration points

This file connects GFX11 ASIC setup code to the IMU implementation in `imu_v11_0.c`. Assigning `gfx_v11_0_imu_funcs` into the GFX/IMU function pointer slot enables firmware loading and IMU start flows.

## Risks

The header is minimal; the main risk is a missing or mismatched implementation symbol. It does not enforce that the caller is targeting a supported GFX11 variant.

## Test/build signals

Compile/link coverage should confirm `gfx_v11_0_imu_funcs` resolves. Runtime validation is indirect through successful GFX11 IMU firmware initialization and start.
