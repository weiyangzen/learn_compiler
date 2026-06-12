# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/oproxy.h

## Purpose
This NVKM core header defines the shared contract for proxy object wrapper that forwards child object creation and lifecycle calls. It is part of the low-level Nouveau kernel object model and exposes the structs, callback tables, helper macros, and constructor/destructor prototypes used by concrete GPU-family implementations.

## Important APIs/Data Structures
- Data structures: `nvkm_oproxy`, `nvkm_oproxy_func`, `nvkm_object`, `nvkm_oclass`.
- Enums: `nvkm_suspend_state`.
- Functions/prototypes: `nvkm_oproxy_ctor`, `nvkm_oproxy_new_`.
- Macros/constants: `__NVKM_OPROXY_H__`, `nvkm_oproxy`.

## Control Flow
The header defines lifecycle and dispatch shape rather than implementing it. Callers construct the object, bind a function table, then use the exported helpers/macros to route init/fini, mapping, allocation, lookup, logging, or access operations through that table. The control flow is therefore indirect and depends on the concrete NVKM implementation selected for the GPU.

## Dependencies
- Includes: `<core/object.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated across NVKM engines, subdevices, and memory-management code. Concrete GPU-family modules include this header to share proxy object wrapper that forwards child object creation and lifecycle calls semantics while keeping implementation-specific function tables elsewhere.

## Risks
This header participates in shared NVKM infrastructure, so callback-table or lifetime changes have broad blast radius. The main risks are reference-count imbalance, missing optional callback checks, lock/order assumptions hidden behind helper macros, and inconsistent semantics across GPU-family implementations of proxy object wrapper that forwards child object creation and lifecycle calls.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nvkm_oproxy_new_` must match their implementations and device-selection tables. Runtime validation comes indirectly through NVKM object/subdevice/device initialization and teardown paths.
