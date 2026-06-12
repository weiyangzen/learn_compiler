# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v12_0.h

## Purpose

This header exposes the GFX12.0 IMU callback table to the AMDGPU GFX/IP setup code.

## Important APIs/data structures

The only exported declaration is `extern const struct amdgpu_imu_funcs gfx_v12_0_imu_funcs;`. The table is implemented by `imu_v12_0.c`.

## Control flow

There is no runtime flow in the header. Consumers assign or reference the callback table, then invoke its function pointers during firmware load, setup, start, and RLC RAM programming.

## Dependencies

Consumers need the `struct amdgpu_imu_funcs` type from AMDGPU IMU/common headers. The include guard prevents duplicate declarations.

## Integration points

This file connects GFX12.0 ASIC setup code to the IMU implementation. It is the stable symbol boundary between IP discovery/assembly and the version-specific IMU operations.

## Risks

The header does not validate hardware version; incorrect table selection would call the wrong firmware and register programming code. Linkage also depends on `imu_v12_0.c` being built for configurations that reference the symbol.

## Test/build signals

Compile/link validation should resolve `gfx_v12_0_imu_funcs`. Runtime signals are indirect through successful GFX12.0 IMU initialization and reset completion.
