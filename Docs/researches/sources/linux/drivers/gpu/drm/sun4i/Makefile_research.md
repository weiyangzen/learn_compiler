# Research: sources/linux/drivers/gpu/drm/sun4i/Makefile

## Purpose
This Makefile groups the Allwinner sun4i DRM objects into composite modules for the core driver, legacy backend/frontend, HDMI, TCON, DSI, DW HDMI, DE2 mixer, and TCON TOP.

## Important APIs/Data Structures
Composite object lists include `sun4i-drm-y` (`sun4i_drv.o`, `sun4i_framebuffer.o`), `sun4i-backend-y` (`sun4i_backend.o`, `sun4i_layer.o`), `sun4i-frontend-y` (`sun4i_frontend.o`), `sun4i-drm-hdmi-y`, `sun8i-drm-hdmi-y`, `sun8i-mixer-y`, and `sun4i-tcon-y`. `obj-$(CONFIG_...)` lines tie each composite to its Kconfig symbol.

## Control Flow
Kbuild emits the core `sun4i-drm` module when `CONFIG_DRM_SUN4I` is enabled. The TCON, TV, and DRC objects are also tied to the root symbol. Legacy frontend is included under an `ifdef CONFIG_DRM_SUN4I_BACKEND` gate and then tied to `CONFIG_DRM_SUN4I`, so it is built only when backend support is configured.

## Dependencies
The object layout depends on symbols from `Kconfig`. Many objects refer to headers and symbols from neighboring files not all listed here, such as TCON, layer, HDMI encoder/I2C, DSI, mixer, and scaler code.

## Integration Points
The Makefile defines module boundaries visible to component binding: the DRM master, TCON, backend, frontend, HDMI, and mixer can bind as separate platform drivers while sharing internal headers and exported symbols.

## Risks
The conditional frontend inclusion is easy to miss: frontend helpers needed by `sun4i_backend.c` are only built when backend support is configured. Composite modules must include all required helper objects or unresolved symbols will appear at link time.

## Test/Build Signals
Build matrix tests should cover `CONFIG_DRM_SUN4I` alone, with `CONFIG_DRM_SUN4I_BACKEND`, with HDMI, with DSI, with DW HDMI, and with mixer/TCON TOP. Successful builds confirm the object grouping matches symbol references.
