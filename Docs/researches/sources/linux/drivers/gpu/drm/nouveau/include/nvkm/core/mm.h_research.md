# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/mm.h

## Purpose
This NVKM core header defines the shared contract for small heap allocator nodes, holes, aligned allocations, and range accounting. It is part of the low-level Nouveau kernel object model and exposes the structs, callback tables, helper macros, and constructor/destructor prototypes used by concrete GPU-family implementations.

## Important APIs/Data Structures
- Data structures: `nvkm_mm_node`, `list_head`, `nvkm_mm`.
- Functions/prototypes: `nvkm_mm_initialised`, `nvkm_mm_init`, `nvkm_mm_fini`, `nvkm_mm_head`, `nvkm_mm_tail`, `nvkm_mm_free`, `nvkm_mm_dump`, `nvkm_mm_heap_size`, `nvkm_mm_contiguous`, `nvkm_mm_addr`, `nvkm_mm_size`.
- Macros/constants: `__NVKM_MM_H__`, `NVKM_MM_HEAP_ANY`, `NVKM_MM_TYPE_NONE`, `NVKM_MM_TYPE_HOLE`.

## Control Flow
The header defines lifecycle and dispatch shape rather than implementing it. Callers construct the object, bind a function table, then use the exported helpers/macros to route init/fini, mapping, allocation, lookup, logging, or access operations through that table. The control flow is therefore indirect and depends on the concrete NVKM implementation selected for the GPU.

## Dependencies
- Includes: `<core/os.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated across NVKM engines, subdevices, and memory-management code. Concrete GPU-family modules include this header to share small heap allocator nodes, holes, aligned allocations, and range accounting semantics while keeping implementation-specific function tables elsewhere.

## Risks
This header participates in shared NVKM infrastructure, so callback-table or lifetime changes have broad blast radius. The main risks are reference-count imbalance, missing optional callback checks, lock/order assumptions hidden behind helper macros, and inconsistent semantics across GPU-family implementations of small heap allocator nodes, holes, aligned allocations, and range accounting.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Runtime validation comes indirectly through NVKM object/subdevice/device initialization and teardown paths.
