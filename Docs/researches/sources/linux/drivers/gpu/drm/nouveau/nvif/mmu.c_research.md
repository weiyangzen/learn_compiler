# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/mmu.c

## Purpose
Constructs an NVIF MMU object and discovers memory heaps, memory types, kind values, DMA limits, and the preferred memory class.

## Important APIs/data structures
Exports `nvif_mmu_ctor()` and `nvif_mmu_dtor()`. Important fields are `dmabits`, `heap[]`, `type[]`, `kind[]`, `kind_inv`, and selected `mem` class.

## Control flow
Constructor creates the MMU object, copies counts from `nvif_mmu_v0`, chooses a memory class with `nvif_mclass()`, allocates discovery arrays, queries each heap/type by method, and optionally queries the kind table. On any failure it calls the destructor.

## Dependencies
Depends on NVIF object methods, class IDs for GF100/NV50/NV04 memory, and MMU interface `if0008`.

## Integration points
Memory allocation (`nvif_mem`) and VMM creation (`nvif_vmm`) both depend on MMU discovery results.

## Risks
All counts are trusted from the server object, so allocation and method queries must stay ABI-compatible. A missing memory class prevents downstream memory allocation even if MMU object construction succeeded.

## Test/build signals
Runtime signals include successful heap/type/kind enumeration on several chip generations and graceful failure on unsupported MMU classes.
