# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ram.c

## Purpose
Implements generic Nouveau VRAM memory objects and common RAM construction/destruction/allocation helpers.

## Important APIs/Data Structures
Data/function tables and macros:
- `nvkm_vmm_map map`
- `nvkm_memory_func nvkm_vram`
- `nvkm_vram`
Important functions:
- `nvkm_vram_kmap`
- `nvkm_vram_map`
- `nvkm_vram_size`
- `nvkm_vram_addr`
- `nvkm_vram_page`
- `nvkm_vram_target`
- `nvkm_vram_dtor`
- `nvkm_ram_wrap`
- `nvkm_ram_get`
- `nvkm_ram_init`
- `nvkm_ram_del`
- `nvkm_ram_ctor`
- `nvkm_ram_new_`
Function-table hooks set in this file:
- `dtor`
- `map`

## Control Flow
`nvkm_ram_get()` allocates an `nvkm_vram` object, locks the RAM allocator, allocates one or more `nvkm_mm_node`s from head or tail, and wires the result into the `nvkm_memory` interface. `nvkm_ram_wrap()` creates a fixed node around an existing physical VRAM range. `nvkm_ram_ctor()` initializes type, size, mutex, and the VRAM allocator; `nvkm_ram_del()` unwinds chipset state and allocator state.

## Dependencies
Local includes and kernel/Nouveau headers used here: `ram.h`, `core/memory.h`, `subdev/instmem.h`, `subdev/mmu.h`

## Integration Points
The `nvkm_memory_func` implementation plugs VRAM into VMM mapping, instmem wrapping, target/page/addr/size queries, and the common `nvkm_mm` allocator used by all RAM constructors.

## Risks
Allocation and destructor paths rely on correct node-chain ownership. Contiguous-address reporting returns `~0ULL` for fragmented allocations, so callers must handle non-contiguous VRAM correctly.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
