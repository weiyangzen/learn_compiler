# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_frontend.c

## Purpose
`sun4i_frontend.c` drives the legacy Allwinner display frontend, a preprocessing block used for scaling, tiled buffers, and YUV-to-RGB conversion before feeding the backend. It exports helper functions consumed by the backend and binds as a component with runtime PM.

## Important APIs/Data Structures
Exported functions include `sun4i_frontend_init()`, `sun4i_frontend_exit()`, `sun4i_frontend_enable()`, `sun4i_frontend_update_buffer()`, `sun4i_frontend_update_coord()`, `sun4i_frontend_update_formats()`, and `sun4i_frontend_format_is_supported()`. Static coefficient tables initialize scaler filters and BT.601 YUV-to-RGB conversion. `struct sun4i_frontend_data` supplies hardware quirks for coefficient access and phase values.

## Control Flow
Runtime resume sets the module clock to 300 MHz, enables bus/module/RAM clocks, resets the block, enables it, and initializes scaler coefficients. Backend code calls `sun4i_frontend_init()` to runtime-resume the frontend before use, then programs buffer addresses/strides, input/output formats, CSC/bypass state, scaler sizes/factors, and starts processing. Component bind maps MMIO, creates a regmap, acquires reset/clocks, stores match data, adds the frontend to `sun4i_drv.frontend_list`, and enables runtime PM.

## Dependencies
The file depends on component framework, runtime PM, clocks, resets, regmap MMIO, DRM framebuffer/format helpers, DMA framebuffer helpers, and local `sun4i_drv.h`/`sun4i_frontend.h`.

## Integration Points
`sun4i_backend.c` discovers frontends through `sun4i_drv.frontend_list` and uses exported helpers when a plane requires scaling or a format unsupported directly by the backend. The exported BT.601 coefficient table is also used by backend YUV configuration.

## Risks
Alpha output is noted as incomplete for some hardware. Tiled mode requires careful stride and tile-boundary offset programming. Format support differs by modifier; unsupported modifiers must be rejected before programming. Runtime PM lifetime is coordinated by backend teardown and vblank quirks.

## Test/Build Signals
Build occurs when legacy backend support enables frontend compilation. Runtime tests should cover linear and Allwinner tiled buffers, packed/semi-planar/planar YUV formats, RGB bypass, scaling up/down, frontend runtime suspend/resume, and teardown without visible artifacts.
