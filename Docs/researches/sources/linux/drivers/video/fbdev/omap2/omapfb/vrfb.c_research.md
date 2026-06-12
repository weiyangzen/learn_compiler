# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/vrfb.c

## Purpose
`vrfb.c` implements the OMAP VRFB rotation engine support used by framebuffer clients to expose rotated virtual views of a physical framebuffer. It manages VRFB contexts, maps rotation-address windows, calculates memory-size constraints, programs SMS rotation registers, and restores context after power events.

## Important APIs/Data Structures
- Exported APIs: `omap_vrfb_adjust_size()`, `omap_vrfb_min_phys_size()`, `omap_vrfb_max_height()`, `omap_vrfb_setup()`, `omap_vrfb_map_angle()`, `omap_vrfb_request_ctx()`, `omap_vrfb_release_ctx()`, `omap_vrfb_supported()`, and `omap_vrfb_restore_context()`.
- `struct vrfb_ctx` caches each hardware context's base, physical base address, control register value, and size register value.
- Global `ctx_map` tracks allocated contexts; `ctx_lock` serializes context allocation/release.
- Register helpers write `SMS_ROT_CONTROL`, `SMS_ROT_SIZE`, and `SMS_ROT_PHYSICAL_BA` for each context.
- VRFB constants define 2048x2048 virtual view size, page geometry, SMS register bit offsets, and per-rotation virtual base stride.

## Control Flow
- Built-in platform probe maps the SMS register resource, counts VRFB context resources, allocates `ctxs`, records each context base address, and marks VRFB support loaded.
- Clients request a context by scanning `ctx_map`, reserving four rotation memory windows with `request_mem_region()`, and storing their physical addresses in the caller's `struct vrfb`.
- `omap_vrfb_setup()` handles YUV width/bytes-per-pixel quirks, validates 2- or 4-byte pixel paths, aligns virtual width and height, caches control/size/physical register values, writes hardware, and stores offsets/resolution in `struct vrfb`.
- `omap_vrfb_map_angle()` maps a selected rotation view with `ioremap_wc()` based on image height and VRFB line length.
- Release frees all reserved rotation windows and marks the context unused. Context restore iterates allocated contexts and rewrites cached hardware registers.

## Dependencies
- Linux platform driver, devm resource mapping/allocation, I/O memory, mutex, bitops, module/export APIs, and resource reservation.
- Public VRFB interface from `<video/omapvrfb.h>`.
- OMAP fb core depends on these exports when `rotation_type == OMAP_DSS_ROT_VRFB`.

## Integration Points
- Registered with `builtin_platform_driver_probe()` under platform driver name `omapvrfb`.
- OMAP fb memory allocation requests VRFB contexts for VRFB-rotated regions and releases them during framebuffer memory free.
- OMAP fb mode setup calls `omap_vrfb_setup()` and maps the zero-degree view before exposing `screen_base`.
- Power management or client resume paths can call `omap_vrfb_restore_context()` to restore SMS hardware state.

## Risks
- `omap_vrfb_request_ctx()` calls `omap_vrfb_release_ctx()` while holding `ctx_lock`; because release also locks `ctx_lock`, error paths around partial reservation are sensitive to mutex recursion/deadlock semantics.
- Context allocation supports only the number of platform resources supplied; no free context returns `-EBUSY`.
- Size helpers return zero when rounded width exceeds `OMAP_VRFB_LINE_LEN`; callers must treat zero as unsupported.
- `omap_vrfb_setup()` uses `BUG()` for unsupported bytes-per-pixel values, so callers must validate modes first.
- Rotation windows are reserved at fixed hardware-provided addresses, so conflicts with other mappings will fail context setup.

## Test/Build Signals
- Build must include the OMAP VRFB platform device definitions and `<video/omapvrfb.h>`.
- Probe success is reflected by `omap_vrfb_supported()` returning true.
- Runtime tests should request/release contexts repeatedly, map each rotation angle, validate min-size/max-height calculations, and verify context restoration after suspend/resume.
- Integration tests should run OMAP fb with `vrfb=y`, rotated modes, YUV formats, and memory pressure cases that exercise size rejection.
