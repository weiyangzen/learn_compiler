# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/os.h

## Purpose
This NVKM core header defines the shared contract for OS abstraction glue, list traversal macros, and blob lifetime helper. It is part of the low-level Nouveau kernel object model and exposes the structs, callback tables, helper macros, and constructor/destructor prototypes used by concrete GPU-family implementations.

## Important APIs/Data Structures
- Data structures: `nvkm_blob`.
- Functions/prototypes: `nvkm_blob_dtor`.
- Macros/constants: `__NVKM_OS_H__`, `nvkm_list_find_next`, `nvkm_list_find`, `nvkm_list_foreach`.

## Control Flow
The header defines lifecycle and dispatch shape rather than implementing it. Callers construct the object, bind a function table, then use the exported helpers/macros to route init/fini, mapping, allocation, lookup, logging, or access operations through that table. The control flow is therefore indirect and depends on the concrete NVKM implementation selected for the GPU.

## Dependencies
- Includes: `<nvif/os.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated across NVKM engines, subdevices, and memory-management code. Concrete GPU-family modules include this header to share OS abstraction glue, list traversal macros, and blob lifetime helper semantics while keeping implementation-specific function tables elsewhere.

## Risks
This header participates in shared NVKM infrastructure, so callback-table or lifetime changes have broad blast radius. The main risks are reference-count imbalance, missing optional callback checks, lock/order assumptions hidden behind helper macros, and inconsistent semantics across GPU-family implementations of OS abstraction glue, list traversal macros, and blob lifetime helper.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Runtime validation comes indirectly through NVKM object/subdevice/device initialization and teardown paths.
