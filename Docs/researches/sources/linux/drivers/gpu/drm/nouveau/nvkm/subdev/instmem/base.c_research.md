# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/base.c

## Purpose
Implements the generic instance-memory subdev lifecycle and instance-object save/restore helpers used by generation-specific backends.

## Important APIs/Data Structures
Important functions include `nvkm_instobj_load`, `nvkm_instobj_save`, `nvkm_instobj_dtor`, `nvkm_instmem_rd32`, `nvkm_instmem_wr32`, `nvkm_instmem_boot`, `nvkm_instmem_init`, `nvkm_instmem_fini`, `nvkm_instmem_oneinit`, `nvkm_instmem_dtor`, `nvkm_instmem_ctor`, and `nvkm_instmem_new_`. It uses `struct nvkm_instmem`, `struct nvkm_instobj`, `nvkm_memory`, and BAR mapping helpers.

## Control Flow
Object save/load copies instance object contents between backing memory and preserved buffers around suspend/resume. Subdev init/fini call backend resume/suspend hooks, boot initializes required state, and rd32/wr32 route through backend memory pointer helpers.

## Dependencies
Depends on `priv.h`, BAR subdev access, and memory-function callbacks supplied by backends such as GK20A or GH100.

## Integration Points
Core layer used by all instmem implementations. Higher-level GPU context, channel, and memory-management code relies on it for instance object allocation and access.

## Risks
Save/restore correctness is critical for suspend. Incorrect mapping, size, or BAR access can corrupt instance memory. Backend function pointers must be present for operations used by the core.

## Test/Build Signals
Runtime signals include successful oneinit/init/fini cycles, preserved instance objects across suspend/resume, and valid rd32/wr32 access through backend memory objects.
