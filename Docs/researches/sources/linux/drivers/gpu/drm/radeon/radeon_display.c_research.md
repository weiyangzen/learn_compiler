# Research: sources/linux/drivers/gpu/drm/radeon/radeon_display.c

## Purpose
`radeon_display.c` implements the KMS display core for Radeon: CRTC initialization, gamma/LUT programming, page flips, framebuffer creation, mode configuration, connector/encoder setup, display PLL calculations, audio-format block allocation, display priority, scaling/underscan fixups, and scanout position queries.

## Important APIs and Data Structures
- `radeon_modeset_init()` and `radeon_modeset_fini()` initialize and tear down DRM mode config, properties, I2C, CRTCs, connectors, encoders, HPD, AFMT, polling, and late PM.
- `radeon_crtc_funcs` wires Radeon CRTC operations into DRM core: cursor, gamma, config, destroy, page flip target, vblank counter, vblank enable/disable, and timestamp.
- `radeon_crtc_page_flip_target()`, `radeon_flip_work_func()`, `radeon_crtc_handle_vblank()`, and `radeon_crtc_handle_flip()` implement asynchronous page-flip submission and completion.
- `radeon_compute_pll_avivo()` and `radeon_compute_pll_legacy()` compute pixel clock PLL dividers for newer and legacy display engines.
- `radeon_framebuffer_init()` and `radeon_user_framebuffer_create()` create GEM-backed framebuffers.
- `radeon_get_crtc_scanoutpos()` and `radeon_get_crtc_scanout_position()` expose scanout timing to DRM vblank helpers.

## Control Flow
Modeset init starts by calling `drm_mode_config_init()`, setting mode limits by ASIC generation, creating connector properties, initializing I2C, allocating CRTCs, discovering connectors/encoders from AtomBIOS or COMBIOS, initializing DIG/PLL blocks, enabling HPD, allocating HDMI/DP audio blocks, and starting DRM polling. CRTC init allocates `struct radeon_crtc`, creates a high-priority flip workqueue, registers DRM CRTC funcs, sets gamma size and cursor limits, and dispatches to AtomBIOS or legacy CRTC setup.

Page flips allocate `struct radeon_flip_work`, reference the old BO, reserve and pin the new BO in VRAM, capture the new BO fence, calculate scanout base including legacy tiling offsets, set `flip_status` under `event_lock`, update the primary FB pointer, and queue flip work. The work waits on fences, may trigger GPU reset on deadlock, waits out risky vblank windows, enables page-flip IRQs, writes the hardware page-flip register, and marks the flip submitted. Completion is delivered from page-flip IRQs or vblank polling, sends the DRM event, releases vblank/IRQ references, and queues old-BO unpin work.

## Dependencies
This file depends heavily on DRM CRTC, framebuffer, EDID, vblank, GEM framebuffer, probe, and runtime PM helpers. Radeon dependencies include BO reserve/pin/unpin, fences, IRQs, HPD, AtomBIOS and legacy connector/CRTC/encoder setup, I2C, PM, ASIC generation macros, register access macros, and hardware page-flip/scanout helpers.

## Integration Points
`radeon_device.c` calls modeset init/fini and suspend/resume display helpers. `radeon_drv.c` exposes dumb buffer creation/mapping through functions in this file and `radeon_gem.c`. `radeon_fbdev.c` uses `radeon_framebuffer_init()`. Encoder helpers from `radeon_encoders.c` are called during connector setup. Fence and reset code integrate with page flips when scanout BO fences stall.

## Risks
Page flipping spans DRM event locks, workqueues, BO reservation, vblank references, IRQ references, and GPU reset; missed cleanup can leak a vblank ref, leave a BO pinned, or lose a userspace event. Imported dma-buf objects are rejected for scanout because they cannot reliably migrate to VRAM, and weakening that rule can break display. PLL computation uses many ASIC flags and bounds; bad dividers can produce unstable modes. Scanout position code has generation-specific register decoding and documented vblank IRQ timing fudges, so regressions can affect vblank timestamps and flip completion races.

## Test and Build Signals
Build should cover pre-AVIVO, AVIVO, DCE4, DCE5/DCE8, AtomBIOS, and legacy paths. Runtime signals include successful connector printout, correct mode enumeration, page flips completing with DRM events, no `flip queue: crtc already busy` under normal use, stable vblank timestamps, working fb creation rejection for imported dma-bufs, and valid suspend/resume restoration of modes. Display tests should include HDMI underscan, panel scaling, async flips on supported ASICs, and legacy scanout offsets.
