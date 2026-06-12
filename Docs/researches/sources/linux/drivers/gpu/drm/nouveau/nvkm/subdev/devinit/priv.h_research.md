# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/devinit/priv.h

## Purpose
This private header defines the internal devinit callback ABI and shared constructor/utility declarations.

## Important APIs/Data Structures
It defines `nvkm_devinit(p)` and `struct nvkm_devinit_func`, with callbacks for destructor, preinit, init, post, MMIO filtering, memory init, PLL setting, and engine disable. It declares `r535_devinit_new`, `nvkm_devinit_ctor`, `nvkm_devinit_disable`, `nv04_devinit_post`, and `tu102_devinit_post`.

## Control Flow
No standalone execution exists. The callback table controls `base.c` lifecycle dispatch and BIOS init integration.

## Dependencies
Includes `<subdev/devinit.h>` and expects NVKM device/subdev types.

## Integration Points
Every devinit implementation in this subset includes this header directly or through generation headers. R535 wrapping uses this ABI to copy only selected hooks.

## Risks
Callback NULLability must match `base.c` checks. `nvkm_devinit_pll_set` does not guard a missing `pll_set`, so function tables used with PLL opcodes must provide one.

## Test/Build Signals
Compile all devinit files and run BIOS init scripts that exercise post, MMIO, memory init, and PLL hooks.
