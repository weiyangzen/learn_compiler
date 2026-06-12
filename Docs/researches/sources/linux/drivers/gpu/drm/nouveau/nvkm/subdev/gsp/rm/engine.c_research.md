# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/engine.c

## Purpose
`engine.c` provides generic NVKM engine wrappers whose user-visible engine objects are allocated through GSP-RM instead of direct hardware setup.

## Important APIs/Data Structures
`struct nvkm_rm_engine_obj` wraps an `nvkm_object` and RM object. `nvkm_rm_engine_obj_new` dispatches allocation by engine type to CE, GR, NVDEC, NVENC, NVJPG, or OFA RM APIs. `nvkm_rm_engine_ctor` creates an `nvkm_engine_func` with one or more supported classes. `nvkm_rm_engine_new` chooses class IDs from `nvkm_rm_gpu`.

## Control Flow
User object construction finds the owning `nvkm_chan`, then allocates the matching RM object under that channel. Destruction frees the RM object. Engine construction builds class descriptors and registers the engine with NVKM.

## Dependencies
It depends on RM GPU metadata, engine/FIFO channel objects, NVKM object classes, and versioned RM engine allocation APIs.

## Integration Points
It lets existing NVKM engine/user object paths work while GSP-RM owns actual engine allocation.

## Risks
Unsupported engine types return `-EINVAL`. Incorrect class metadata or instance values cause RM allocation failures. Object destructor must always free RM allocations to avoid firmware-side leaks.

## Test/Build Signals
Runtime signals are successful user object creation for CE/GR/NVDEC/NVENC/NVJPG/OFA and RM object free on close.
