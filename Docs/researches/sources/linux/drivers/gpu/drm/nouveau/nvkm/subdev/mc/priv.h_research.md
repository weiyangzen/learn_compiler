# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mc/priv.h

## Purpose
Defines the private MC function table, reset-map format, device enable callback format, and shared declarations used across MC implementations.

## Important APIs/Data Structures
Important structures are `struct nvkm_mc_map`, `struct nvkm_mc_func`, and nested `struct nvkm_mc_device_func`. It declares constructors and shared helpers from NV04, NV17, NV44, NV50, GF100, GK104, GP100, and GT215 paths.

## Control Flow
Generation files populate `nvkm_mc_func` and pass it to `nvkm_mc_new_()`. Base code dispatches init, interrupt registration, reset, enable, disable, enabled, and `unk260` through this contract.

## Dependencies
Depends on public `subdev/mc.h`.

## Integration Points
This header is the MC integration contract for all listed MC source files.

## Risks
Signature drift or missing externs would break cross-generation reuse. The `noauto` field is meaningful only if base reset code continues to honor it.

## Test/Build Signals
Build signal is compile-time checking across all MC files. Runtime signal is callback dispatch through base MC without missing required `device` functions.
