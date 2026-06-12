# Research: sources/linux/drivers/gpu/drm/kmb/kmb_drv.h

## Purpose
This header defines the central private state and MMIO helpers for the Keem Bay DRM display driver. It is shared by the KMB CRTC, plane, DSI, and platform driver code.

## Important APIs/Data Structures
`struct kmb_clock` stores LCD and PLL clocks. `struct kmb_drm_private` embeds `struct drm_device`, DSI state, LCD MMIO, clocks, one CRTC, plane pointers, suspended atomic state, IRQ state, display init cache, per-plane status, and DMA-underflow recovery fields. Inline helpers include `to_kmb`, `crtc_to_kmb_priv`, `kmb_write_lcd`, `kmb_read_lcd`, `kmb_set_bitmask_lcd`, and `kmb_clr_bitmask_lcd`. Public prototypes are `kmb_setup_crtc` and `kmb_set_scanout`.

## Control Flow
The header itself has no runtime sequence, but its inline MMIO helpers are used throughout atomic CRTC/plane updates and IRQ paths to read-modify-write LCD registers.

## Dependencies
It includes DRM device types plus local `kmb_plane.h` and `kmb_regs.h`. Users also need Linux clock, IO accessor, and spinlock declarations via their C-file includes.

## Integration Points
`kmb_drv.c` allocates `struct kmb_drm_private` with `devm_drm_dev_alloc`; `kmb_crtc.c` accesses CRTC and clock fields; `kmb_plane.c` accesses init config, plane status, and LCD MMIO; `kmb_dsi.c` receives the DSI pointer stored here.

## Risks
The DRM device is embedded, so container conversions must use the exact type. LCD helpers perform raw MMIO operations without barriers beyond `readl`/`writel`; callers must manage locking and ordering. Min/max constants are mostly fixed to 1920x1080, limiting mode flexibility.

## Test/Build Signals
Compilation of all KMB objects validates type sharing. Runtime signals include successful probe, CRTC setup, plane update, vblank handling, and suspend/resume using the embedded state.
