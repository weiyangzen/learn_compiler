# Research: sources/linux/drivers/gpu/drm/sprd/sprd_dpu.h

## Purpose
Declares shared DPU structures, register helpers, interface enums, and run/stop prototypes for the Unisoc DRM driver.

## Important APIs/data structures
Defines `SPRD_DPU_IF_DPI`, `SPRD_DPU_IF_EDPI`, `struct dpu_context`, `struct sprd_dpu`, `to_sprd_crtc()`, `dpu_reg_set()`, `dpu_reg_clr()`, `layer_reg_rd()`, and `layer_reg_wr()`.

## Control flow
Implementation code uses the inline helpers to manipulate DPU global and per-layer MMIO registers. DSI code uses `sprd_dpu_run()` and `sprd_dpu_stop()` during encoder enable/disable.

## Dependencies
Includes Linux device/platform/delay/videomode headers and DRM CRTC/fourcc/print/vblank headers.

## Integration points
Included by `sprd_dpu.c` and `sprd_dsi.c`; it is the shared contract for CRTC conversion and display-controller lifecycle.

## Risks
Register helpers perform relaxed/raw MMIO without explicit locking. Callers must ensure the DPU context is mapped, powered, and sequenced correctly.

## Test/build signals
Compile coverage comes from DPU and DSI objects. Runtime validation is correct MMIO access during modeset and encoder enable/disable.
