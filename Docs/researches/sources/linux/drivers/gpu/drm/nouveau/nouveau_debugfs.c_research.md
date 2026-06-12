# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_debugfs.c

## Purpose
Implements Nouveau debugfs files for VBIOS dump, strap register peek, performance state inspection/control, GPUVA information, and module-level debugfs directory management.

## Important APIs/Data Structures
Uses `struct nouveau_debugfs` with an nvif control object. Files include `vbios.rom`, `strap_peek`, GPUVA info, and writable `pstate`. Key functions are `nouveau_drm_debugfs_init`, `nouveau_debugfs_init`, `nouveau_debugfs_fini`, `nouveau_module_debugfs_init`, and `nouveau_module_debugfs_fini`.

## Control Flow
Per-device init allocates `drm->debugfs` and constructs an `NVIF_CLASS_CONTROL` object. DRM minor debugfs init creates custom files, registers DRM info files, and sets `vbios.rom` inode size. Pstate reads query count and attributes, formatting AC/DC/current state; writes parse optional `dc:`/`ac:` prefixes and `none`/`auto`/hex state, runtime-resume the GPU, and call `NVIF_CONTROL_PSTATE_USER`.

## Dependencies
Depends on debugfs, seq_file, DRM debugfs helpers, pm_runtime, nvif control methods, Nouveau DRM/client state, and UVMM locks for GPUVA output.

## Integration Points
`nouveau_drm.c` wires device debugfs init/fini and module root creation/removal. GPUVA reporting integrates with per-client UVMM structures. Pstate control depends on nvkm/nvif power management support behind the control object.

## Risks
Debugfs operations runtime-resume hardware and can fail while suspended or unplugged. Pstate parsing accepts small user buffers only. GPUVA iteration must hold `clients_lock` and per-UVMM locks to avoid races with client teardown.

## Test/Build Signals
Requires `CONFIG_DEBUG_FS`. Runtime checks include presence of `nouveau` debugfs entries, readable VBIOS size, valid strap reads across runtime PM, pstate read/write behavior, and GPUVA output while clients have VM_BIND mappings.
