# Research: sources/linux/drivers/gpu/drm/tidss/tidss_drv.c

## Purpose
Provides the TIDSS platform DRM driver: device allocation, platform probe/remove/shutdown, PM hooks, DRM driver registration, fbdev/client setup, and top-level runtime power helpers.

## Important APIs/Data Structures
Exports `tidss_runtime_get` and `tidss_runtime_put`. Defines `tidss_driver`, `tidss_platform_driver`, `tidss_pm_ops`, and OF match entries mapping compatibles to `dispc_features`. Uses `struct tidss_device` as the DRM-private container.

## Control Flow
`tidss_probe` allocates the DRM device, stores feature data, initializes IRQ locking, calls `dispc_init`, initializes OLDI bridges, enables runtime PM, initializes KMS, installs IRQs, starts polling, registers DRM, removes conflicting apertures, and sets up clients. Remove unregisters DRM, shuts down atomic state, uninstalls IRQs, disables PM, deinitializes OLDI, and clears DISPC.

## Dependencies
Depends on Linux platform, PM runtime, OF, aperture, module support, and DRM managed allocation, GEM DMA, fbdev DMA, KMS helper, and client setup APIs. Local dependencies are DISPC, KMS, IRQ, OLDI, and driver headers.

## Integration Points
This is the lifecycle owner for all TIDSS submodules. It provides PM entry points that delegate to `dispc_runtime_suspend` and `dispc_runtime_resume`.

## Risks
Probe ordering is important: DISPC must exist before OLDI/KMS, and KMS must exist before IRQ mask setup. Error paths must disable runtime PM and deinit OLDI without assuming full registration. Non-PM builds manually resume/suspend DISPC.

## Test/Build Signals
Expected signals are successful platform bind for listed compatibles, DRM device registration, IRQ install, and client setup. Probe failures identify missing resources, clocks, panels/bridges, or KMS initialization errors.
