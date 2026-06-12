# Research: sources/linux/drivers/accel/qaic/qaic_ssr.h

## Purpose
Declares the public QAIC SSR API used by the main driver to register the MHI SSR helper, allocate per-device SSR resources, and clean them up during reset/removal.

## Important APIs/Data Structures
Forward-declares `struct drm_device` and `struct qaic_device`, then exports `qaic_ssr_register()`, `qaic_ssr_unregister()`, `qaic_clean_up_ssr()`, and `qaic_ssr_init()`.

## Control Flow
This header contains declarations only. Runtime sequencing is implemented in `qaic_ssr.c` and driven from `qaic_drv.c`.

## Dependencies
Depends on matching prototypes in `qaic_ssr.c` and on inclusion from QAIC core code.

## Integration Points
Included by `qaic_drv.c` so probe can call `qaic_ssr_init()` and module init/exit can register or unregister the SSR MHI driver.

## Risks
Low-level API drift is the main hazard; the header intentionally keeps type exposure minimal by using forward declarations.

## Test/Build Signals
Compilation confirms symbol/type consistency. Runtime signals are indirect through successful SSR registration and cleanup paths in the main driver.
