# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/object.h

## Purpose
This NVKM core header defines the shared contract for NVKM object base class, method dispatch, notifications, mapping, binding, and client object-tree insertion. It is part of the low-level Nouveau kernel object model and exposes the structs, callback tables, helper macros, and constructor/destructor prototypes used by concrete GPU-family implementations.

## Important APIs/Data Structures
- Data structures: `nvkm_event`, `nvkm_gpuobj`, `nvkm_uevent`, `nvkm_object`, `nvkm_object_func`, `nvkm_client`, `nvkm_engine`, `list_head`, `rb_node`, `nvkm_oclass`.
- Enums: `nvkm_object_map`, `nvkm_suspend_state`.
- Functions/prototypes: `nvkm_object_ctor`, `nvkm_object_new_`, `nvkm_object_new`, `nvkm_object_del`, `nvkm_object_init`, `nvkm_object_fini`, `nvkm_object_mthd`, `nvkm_object_ntfy`, `nvkm_object_map`, `nvkm_object_unmap`, `nvkm_object_bind`, `nvkm_object_insert`, `nvkm_object_remove`.
- Macros/constants: `__NVKM_OBJECT_H__`.

## Control Flow
The header defines lifecycle and dispatch shape rather than implementing it. Callers construct the object, bind a function table, then use the exported helpers/macros to route init/fini, mapping, allocation, lookup, logging, or access operations through that table. The control flow is therefore indirect and depends on the concrete NVKM implementation selected for the GPU.

## Dependencies
- Includes: `<core/oclass.h>`, `<core/suspend_state.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated across NVKM engines, subdevices, and memory-management code. Concrete GPU-family modules include this header to share NVKM object base class, method dispatch, notifications, mapping, binding, and client object-tree insertion semantics while keeping implementation-specific function tables elsewhere.

## Risks
This header participates in shared NVKM infrastructure, so callback-table or lifetime changes have broad blast radius. The main risks are reference-count imbalance, missing optional callback checks, lock/order assumptions hidden behind helper macros, and inconsistent semantics across GPU-family implementations of NVKM object base class, method dispatch, notifications, mapping, binding, and client object-tree insertion.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nvkm_object_new_`, `nvkm_object_new` must match their implementations and device-selection tables. Runtime validation comes indirectly through NVKM object/subdevice/device initialization and teardown paths.
