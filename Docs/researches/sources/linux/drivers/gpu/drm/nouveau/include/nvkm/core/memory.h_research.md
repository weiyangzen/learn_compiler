# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/memory.h

## Purpose
This NVKM core header defines the shared contract for reference-counted NVKM memory objects, target/page metadata, mapping, kernel mapping, tags, and typed accessors. It is part of the low-level Nouveau kernel object model and exposes the structs, callback tables, helper macros, and constructor/destructor prototypes used by concrete GPU-family implementations.

## Important APIs/Data Structures
- Data structures: `nvkm_device`, `nvkm_vma`, `nvkm_vmm`, `nvkm_tags`, `nvkm_mm_node`, `nvkm_memory`, `nvkm_memory_func`, `nvkm_memory_ptrs`, `kref`.
- Enums: `nvkm_memory_target`.
- Functions/prototypes: `nvkm_memory_ctor`, `nvkm_memory_new`, `nvkm_memory_unref`, `nvkm_memory_tags_get`, `nvkm_memory_tags_put`.
- Macros/constants: `__NVKM_MEMORY_H__`, `nvkm_memory_target`, `nvkm_memory_page`, `nvkm_memory_bar2`, `nvkm_memory_addr`, `nvkm_memory_size`, `nvkm_memory_boot`, `nvkm_memory_map`, `nvkm_memory_kmap`, `nvkm_kmap`, `nvkm_done`, `nvkm_ro32`, `nvkm_wo32`, `nvkm_mo32`, `nvkm_wo64`, `nvkm_robj`, `nvkm_wobj`, `nvkm_fill`.

## Control Flow
The header defines lifecycle and dispatch shape rather than implementing it. Callers construct the object, bind a function table, then use the exported helpers/macros to route init/fini, mapping, allocation, lookup, logging, or access operations through that table. The control flow is therefore indirect and depends on the concrete NVKM implementation selected for the GPU.

## Dependencies
- Includes: `<core/os.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership.

## Integration Points
Integrated across NVKM engines, subdevices, and memory-management code. Concrete GPU-family modules include this header to share reference-counted NVKM memory objects, target/page metadata, mapping, kernel mapping, tags, and typed accessors semantics while keeping implementation-specific function tables elsewhere.

## Risks
This header participates in shared NVKM infrastructure, so callback-table or lifetime changes have broad blast radius. The main risks are reference-count imbalance, missing optional callback checks, lock/order assumptions hidden behind helper macros, and inconsistent semantics across GPU-family implementations of reference-counted NVKM memory objects, target/page metadata, mapping, kernel mapping, tags, and typed accessors.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nvkm_memory_new` must match their implementations and device-selection tables. Runtime validation comes indirectly through NVKM object/subdevice/device initialization and teardown paths.
