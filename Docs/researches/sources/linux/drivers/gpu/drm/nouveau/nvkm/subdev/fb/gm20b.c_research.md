# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gm20b.c

## Purpose
Defines the `gm20b_fb_new` framebuffer constructor and chipset-specific `nvkm_fb_func` or `nv50_fb_func` table for `gm20b` hardware.

## Important APIs/Data Structures
Data/function tables and macros:
- `nvkm_fb_func gm20b_fb`
Important functions:
- `gm20b_fb_new`
Function-table hooks set in this file:
- `default_bigpage`
- `dtor`
- `init`
- `init_page`
- `intr`
- `oneinit`
- `sysmem.flush_page_init`

## Control Flow
The file builds a small function table and the public constructor passes it into `nvkm_fb_new_()`, `gf100_fb_new_()`, or `nv50_fb_new_()`. Specifically, it uses the GF100-style constructor for Tegra GM20B with minimal local hooks.

## Dependencies
Local includes and kernel/Nouveau headers used here: `priv.h`, `gf100.h`

## Integration Points
This is a hardware-selection leaf: device probing elsewhere chooses this constructor, which then plugs chipset RAM, tile, page, VPR, sysmem, clock-gating, or GSP-RM hooks into the common FB lifecycle in `base.c`.

## Risks
Most behavior is delegated, so risk is in hook composition. Pairing the wrong RAM constructor, page hook, firmware scrubber, or sysmem flush register with a chipset can break boot, VRAM sizing, or memory-fault diagnostics.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
