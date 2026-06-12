# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/gpuobj.h

## Purpose
Declares NVKM GPU object allocation/wrapping helpers, GPU-object memory callbacks, and memcpy helpers for GPU-resident objects.

## Important APIs/Data Structures
- Structs: `nvkm_gpuobj`, `nvkm_gpuobj_func`, `nvkm_memory`, `nvkm_mm_node`, `nvkm_mm`, `nvkm_vmm`, `nvkm_vma`, `nvkm_device`.
- Functions/prototypes: `u32`, `nvkm_gpuobj_del`, `nvkm_gpuobj_wrap`.
- Macro/register families: `NVOBJ_FLAG_ZERO`, `NVOBJ_FLAG_HEAP`.
- Defines 2 non-guard macro entries in this header.

## Control Flow
The header defines server-side object contracts; concrete implementation files fill function tables and call these helpers during device/client/engine/event/firmware setup, operation dispatch, interrupt handling, and teardown.

## Dependencies
- Direct includes: `core/memory.h`, `core/mm.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with NVKM internal object, subdevice, engine, interrupt, firmware, and memory layers.
- Declarations present: structs `nvkm_gpuobj`, `nvkm_gpuobj_func`, `nvkm_memory`, `nvkm_mm_node`, `nvkm_mm`, `nvkm_vmm`, `nvkm_vma`, `nvkm_device`; functions `u32`, `nvkm_gpuobj_del`, `nvkm_gpuobj_wrap`.

## Risks
These headers define internal lifecycle and dispatch contracts. Incorrect function-table semantics, ownership rules, or register access assumptions can affect many GPU generations and are hard to detect from compile success alone.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated through Nouveau build coverage and subsystem-specific initialization, interrupt, firmware, or object lifecycle tests/execution.
