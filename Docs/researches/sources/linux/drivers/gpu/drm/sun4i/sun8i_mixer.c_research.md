# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_mixer.c

## Purpose
This file implements the Display Engine 2/3/3.3 mixer engine. It maps DRM formats to hardware formats, creates VI/UI planes, commits blend routing and coordinates, programs output size/interlace state, initializes mixer registers, and binds mixer instances into the sun4i DRM engine list.

## Important APIs/Data Structures
- `de2_formats` maps DRM fourcc formats, including RGB, packed YUV, planar YUV, and 10-bit formats, to mixer hardware codes.
- `sun8i_mixer_drm_format_to_hw()` is the format translation API used by layer code.
- `sun8i_engine_ops` supplies commit, layer initialization, and mode-set callbacks to the common `sunxi_engine`.
- `struct sun8i_mixer_cfg` tables describe VI/UI counts, scaler masks, CCSC layout, DE generation, module rate, and DE33 channel map per SoC.
- `sun8i_mixer_bind()` initializes resources, regmaps, clocks, resets, DMA mask, and engine registration.

## Control Flow
Bind restricts DMA to 32-bit addresses, maps main and optional DE33 top/display register regions, deasserts reset, enables bus/mod clocks, optionally sets the module rate, adds the engine to the driver list, clears registers, disables unused sub-engines, and initializes blend defaults. Layer creation allocates VI planes first and UI planes second, with primary selection based on available plane types. Commit iterates atomic planes for the CRTC, routes enabled layers to blend pipes by normalized zpos, updates coordinates/sizes, writes route and pipe enable registers, and triggers double buffering where supported.

## Dependencies
The file depends on Linux component, DMA mask, OF graph/device matching, clk, reset, regmap, and DRM atomic/framebuffer helpers. It integrates local UI/VI layer and common engine APIs.

## Integration Points
TCON engine discovery matches mixer `engine.id` or node. Layer code uses the format translation API and mixer config. CSC, scaler, VI, and UI helpers depend on the register layouts defined by the mixer.

## Risks
DE2/DE3/DE33 register layouts differ; wrong config writes incorrect blocks. The 32-bit DMA restriction is required because hardware stores addresses in single 32-bit registers. Commit assumes normalized zpos maps to blend pipe indices. Some SoC configs rely on fixed module rates and channel maps.

## Test/Build Signals
Build signal is successful mixer and layer helper linkage. Runtime signals include engine list registration, plane creation matching VI/UI counts, correct blending/z-order, visible framebuffer formats, output size updates on mode-set, and no DMA addresses above 32 bits.
