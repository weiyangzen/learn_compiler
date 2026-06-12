# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/dp/dp_hw.h

## Purpose
- Defines the public DP hardware interface and top-level DP state embedded in the hibmc DRM private structure.
- Provides the connector-facing contract used by the DP encoder, HPD interrupt, and debugfs code.

## Important APIs/Data Structures
- `enum hibmc_hpd_status` defines cached HPD states `HIBMC_HPD_OUT` and `HIBMC_HPD_IN`.
- `enum hibmc_dp_cbar_pattern`, `struct hibmc_dp_color_raw`, and `struct hibmc_dp_cbar_cfg` describe the DP colorbar debug controls.
- `struct hibmc_dp` owns the DRM encoder, connector, AUX object, MMIO base, private DP hardware state pointer, colorbar config, and last interrupt status.
- Declares DP control APIs including hardware init, mode set, display enable, colorbar set, link reset, HPD setup, interrupt enable/disable, HPD polling, and link capability accessors.

## Control Flow
- This header has no runtime flow, but its declarations shape the DP path: driver probe initializes `struct hibmc_dp`, connector registration enables AUX/interrupts, encoder enable calls mode-set/display-enable, and HPD ISR calls reset/configuration helpers.

## Dependencies
- Pulls in DRM device, encoder, connector, print, and DisplayPort helper types plus Linux type and delay headers.
- Forward-declares `struct hibmc_dp_dev`, keeping internal link/AUX/SerDes details out of the outer hibmc driver header.

## Integration Points
- Included by `hibmc_drm_drv.h` so the DP object is part of `struct hibmc_drm_private`.
- Included by `hibmc_drm_dp.c`, `hibmc_drm_debugfs.c`, and DP implementation files as the shared top-level API.

## Risks
- The colorbar enum order is ABI-like for debugfs input because pattern numbers are parsed directly from userspace.
- The top-level `struct hibmc_dp` combines DRM object lifetime, MMIO state, and interrupt state; changes must respect DRM registration/unregistration ordering.
- Adding fields to the opaque `hibmc_dp_dev` contract here would leak internal state and increase coupling.

## Test/Build Signals
- Compile success across hibmc DP files verifies prototypes and embedded DRM object types remain synchronized.
- Runtime DP connector registration and debugfs colorbar access exercise most of the declarations from this header.
