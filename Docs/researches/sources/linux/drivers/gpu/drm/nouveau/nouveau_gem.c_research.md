# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_gem.c

## Purpose
`nouveau_gem.c` implements Nouveau's legacy GEM object lifecycle and pushbuf ioctls, plus CPU synchronization and object info reporting.

## Important APIs/Data Structures
Exports include `nouveau_gem_object_funcs`, `nouveau_gem_new()`, `nouveau_gem_ioctl_new()`, `nouveau_gem_ioctl_pushbuf()`, `nouveau_gem_ioctl_cpu_prep()`, `nouveau_gem_ioctl_cpu_fini()`, and `nouveau_gem_ioctl_info()`. Internal helpers manage TTM VM faults, VMA open/close, validation lists, relocation application, and finish cleanup through `struct validate_op`.

## Control Flow
Object creation allocates a Nouveau BO, initializes GEM state, optionally binds `NO_SHARE` objects to the UVMM reservation object, and sets valid domains. Open creates VMAs for non-UVMM NV50+ clients; close tears them down, potentially after the last VMA fence signals. Legacy pushbuf ioctl disables UVMM mixing, copies push/BO/reloc arrays, validates all BOs with ww reservation handling, applies relocations if presumed offsets changed, emits GPFIFO or older DMA push commands, creates a fence, optionally waits for sync mode, then fences/unreserves all BOs and copies updated presumed offsets back to userspace.

## Dependencies
The file depends on DRM GEM/TTM helpers, DMA reservations, ABI16 channels, Nouveau BO/VMM/fence/DMA helpers, NVIF class and push definitions, and user-array copy helpers from `nouveau_drv.h`.

## Integration Points
This is the compatibility/legacy submit path used when UVMM is not initialized. It integrates with TTM VM fault handling, BO placement, VMA tracking, channel push rings, fence reservation updates, and PRIME callbacks declared in `nouveau_gem.h`.

## Risks
The validation path has complex unwind requirements around ww deadlocks, duplicate BOs, kmap relocation buffers, and user copies. Mixing legacy GEM with UVMM is explicitly rejected/disabled to avoid incompatible address-space semantics. Relocation writes must wait for BO idleness and validate offsets against object size.

## Test/Build Signals
Useful signals include successful `GEM_NEW`, `PUSHBUF`, CPU prep/fini, and info ioctls; rejection of excessive push/BO/reloc counts; correct presumed-offset updates on pre-Tesla hardware; and no reservation deadlock or kmap leak warnings under multi-BO submits.
