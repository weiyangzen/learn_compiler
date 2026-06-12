# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v12_1.h

## Purpose

This header publishes the GFX12.1 IMU function table for AMDGPU GFX/IP setup code.

## Important APIs/data structures

The only declaration is `extern const struct amdgpu_imu_funcs gfx_v12_1_imu_funcs;`, implemented in `imu_v12_1.c`.

## Control flow

The header contains no runtime control flow. It provides a symbol that higher-level code can assign into IMU operation slots before invoking firmware load and partition callbacks.

## Dependencies

Consumers must have the `struct amdgpu_imu_funcs` type declared by AMDGPU IMU/common headers. The include guard prevents duplicate declaration.

## Integration points

This file connects GFX12.1 device setup code to the version-specific IMU implementation, including multi-XCC firmware loading and compute partition hooks.

## Risks

The header does not encode capability differences from v12.0, so callers must know that the v12.1 function table does not provide setup/start/RLC RAM callbacks. Incorrect hardware selection would result in wrong firmware/register behavior.

## Test/build signals

Compile/link coverage should resolve `gfx_v12_1_imu_funcs`. Runtime validation is indirect through successful GFX12.1 firmware load and partition operations.
