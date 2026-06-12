# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/devinit/base.c

## Purpose
This file implements the generic NVKM devinit subdevice lifecycle and dispatch wrappers for MMIO filtering, PLL programming, memory init, BIOS post, and engine disable.

## Important APIs/Data Structures
Exports include `nvkm_devinit_mmio`, `nvkm_devinit_pll_set`, `nvkm_devinit_meminit`, `nvkm_devinit_disable`, `nvkm_devinit_post`, and `nvkm_devinit_ctor`. It uses `struct nvkm_devinit_func` from `priv.h` and registers an `nvkm_subdev_func`.

## Control Flow
Preinit runs generation-specific preinit, applies one-shot `NvForcePost`, and unlocks VGA CRTC registers. Init calls the generation init hook. Post runs the generation post hook with `init->post` and then disables inactive engines. Fini marks non-poweroff resumes for full reinit. Destructor calls generation destructor and relocks VGA CRTC registers.

## Dependencies
Dependencies include core config options, VGA register locking helpers, the NVKM subdev framework, and generation-specific function tables.

## Integration Points
Every devinit generation calls `nvkm_devinit_ctor` directly or through `nv04_devinit_new_`/`nv50_devinit_new_`. BIOS init opcode handlers call wrappers like `nvkm_devinit_mmio` and `nvkm_devinit_pll_set`.

## Risks
The post path always calls disable after post, so generation disable hooks must be safe after failed or skipped post. Force-post is one-shot and can change first-boot behavior only.

## Test/Build Signals
Build confirms callback signatures. Runtime signals are correct VGA lock/unlock behavior, `NvForcePost` override, resume-triggered repost, and no unexpected engine disables.
