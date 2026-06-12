# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/disp.h

## Purpose

This header defines the shared state and function prototypes for the NV04 display backend. It is the local contract between display lifecycle, CRTC, DAC, DFP, TV, overlay, cursor, and hardware state code.

## Important APIs/Data Structures

- `enum nv04_fp_display_regs` indexes flat-panel timing arrays.
- `struct nv04_crtc_reg` stores saved or programmed VGA, CRTC, RAMDAC, flat-panel, TV, dithering, cursor, PLL, and palette state for one head.
- `struct nv04_output_reg` stores output register state and bound head.
- `struct nv04_mode_state` contains per-head CRTC register state plus shared PLL/clock selection registers.
- `struct nv04_display` stores current and saved mode state, VGA fonts, DAC user masks, pinned scanout images, flip event, and Nouveau DRM pointer.
- Prototypes expose creation and helper functions such as `nv04_display_create()`, `nv04_crtc_create()`, `nv04_dac_create()`, and `nv04_dfp_create()`.

## Control Flow

The header has no executable flow, but its structures are filled during display creation and state save, modified during mode set, loaded during CRTC commit, and restored during destroy/resume paths. Inline helpers classify hardware capabilities and dispatch BIOS init tables.

## Dependencies

The header depends on Nouveau display objects, BIOS PLL/init interfaces, NVIF events, PCI device IDs, and local Nouveau encoder structures. It includes shared helpers that require access to `nouveau_drm(dev)` and device family information.

## Integration Points

All NV04 display implementation files share `nv04_display(dev)` and the mode-state structures defined here. Encoder files update fields later consumed by `hw.c`; CRTC code prepares and loads these states; display lifecycle code saves/restores them.

## Risks

The state structures mirror undocumented hardware registers and are broad enough that stale fields can affect unrelated outputs. Capability helpers such as `nv_two_heads()`, `nv_gf4_disp_arch()`, and `nv_two_reg_pll()` encode chipset exceptions that must remain consistent with hardware behavior. Any structure layout change affects all NV04 display files.

## Test/Build Signals

Build signals include all `dispnv04` files compiling against this header. Runtime validation is indirect: correct save/restore, dual-head detection, PLL handling, flat-panel routing, DAC user tracking, and flip-event handling all depend on these declarations.
