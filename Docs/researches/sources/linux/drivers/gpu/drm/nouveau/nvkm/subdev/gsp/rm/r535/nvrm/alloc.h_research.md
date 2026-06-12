# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/alloc.h

## Purpose
Defines r535 GSP-RM generic allocation and free RPC payloads used by Nouveau RM object helpers.

## Important APIs/data structures
`rpc_gsp_rm_alloc_v03_00` carries client, parent, object handle, class, status, parameter size, flags, and flexible allocation parameters. `NVOS00_PARAMETERS_v03_00` and `rpc_free_v03_00` describe object-free requests.

## Control flow
This header has no executable flow. Runtime helpers allocate one of these payloads, append class-specific parameters in `params[]`, send `GSP_RM_ALLOC`, and later send the free payload when destroying RM objects.

## Dependencies
Depends on `nvrm/nvtypes.h` for NVIDIA scalar and handle types. The structures are ABI excerpts from NVIDIA open GPU kernel module headers.

## Integration points
Used implicitly by `nvkm_gsp_rm_alloc_get()`, `nvkm_gsp_rm_alloc_wr()`, and `nvkm_gsp_rm_free()` calls visible in the listed r535/r570 C files.

## Risks
Flexible-array sizing and alignment are critical; callers must pass the exact class-specific parameter size. Incorrect handles or parent relationships can leak RM objects or free the wrong object.

## Test/build signals
Build signal is successful compilation of RM allocation helpers and all class allocators. Runtime signal is RM allocation/free RPC success with zero status and no dangling object handles during teardown.
