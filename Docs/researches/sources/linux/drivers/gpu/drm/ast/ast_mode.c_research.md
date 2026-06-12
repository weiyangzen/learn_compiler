# Research: sources/linux/drivers/gpu/drm/ast/ast_mode.c

## Purpose
`ast_mode.c` implements AST KMS mode configuration: primary plane, CRTC state, VGA/VBIOS timing register programming, gamma handling, panic scanout support, and mode-config initialization.

## Important APIs/Data Structures
- Primary formats are `XRGB8888`, `RGB565`, and `C8`.
- `ast_plane_init()` initializes common AST plane metadata and DRM plane registration.
- `struct ast_crtc_state` stores the active format, standard VGA table, and VBIOS enhanced mode entry.
- Mode config callbacks use `drm_gem_fb_create_with_dirty`, atomic helpers, and a custom max-size validator based on VRAM and pitch limits.

## Control Flow
Primary-plane atomic check validates no scaling and records the framebuffer format in CRTC state. Primary update copies damaged shmem/GEM regions into MMIO VRAM and updates color/offset registers when needed. CRTC atomic check validates gamma LUT size, selects standard/VBIOS timing tables, and derives adjusted mode timings. Mode set writes VBIOS mode/color registers, standard VGA registers, CRTC timing, pixel clock, thresholds, sync, and start address. Commit tail serializes register access with `modeset_lock`.

## Dependencies
It depends on DRM atomic, damage, GEM shmem/framebuffer, format conversion, color management, panic helpers, AST VBIOS/tables, AST register helpers, VRAM mapping, cursor initialization, and output initialization functions.

## Integration Points
All generation create paths call `ast_mode_config_init()` after memory setup and capability detection. It initializes primary/cursor planes, CRTC, and the output path selected by `ast->tx_chip`.

## Risks
The timing code relies on VBIOS tables and chip quirks such as hsync precatch/add4. Primary scanout uses a shadow-copy model, so damage tracking and CPU access errors directly affect display updates. Mode validation must keep pitch and VRAM limits consistent with cursor reservation.

## Test/Build Signals
Test primary updates with dirty clips, C8/RGB565/XRGB8888 formats, gamma LUT changes, mode switches across VBIOS tables, cursor interaction during full modesets, and output selection for VGA/SIL164/DP501/ASTDP.
