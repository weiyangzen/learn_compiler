# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/mem.h

## Purpose
Declares private memory allocation and BAR/user mapping helpers for MMU memory backends.

## Important APIs/Data Structures
Exports `nvkm_mem_new_type()`, `nvkm_mem_map_host()`, and generation-specific `*_mem_new()` and `*_mem_map()` prototypes for NV04, NV50, and GF100 families.

## Control Flow
No executable control flow; source files include this header to call the correct backend allocation and mapping routines from MMU function tables and user object paths.

## Dependencies
Depends on `priv.h`, which provides `struct nvkm_mmu` and backend contracts.

## Integration Points
This header connects generation MMU function tables, `umem.c`, and concrete memory backend implementations.

## Risks
Prototype drift would break multiple generation files. The naming convention makes it easy to bind the wrong map helper to a function table.

## Test/Build Signals
Build signal is compile-time signature checking across `mem.c`, `memnv04.c`, `memnv50.c`, `memgf100.c`, and generation MMU files.
