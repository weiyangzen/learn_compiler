# Research: sources/linux/drivers/gpu/drm/msm/dsi/dsi.h

## Purpose

`dsi.h` is the central MSM DSI local interface header. It defines controller ids, the public `struct msm_dsi`, DSI PHY use cases and clock request structures, and prototypes for manager, host, and PHY operations shared across DSI implementation files.

## Important APIs/Data Structures

- `DSI_0`, `DSI_1`, and `DSI_MAX` define the two-controller topology.
- `struct msm_dsi` stores DRM/platform device pointers, MIPI host, PHY, TE source, downstream bridge, PHY device reference, PHY enable state, and controller id.
- `enum msm_dsi_phy_usecase` distinguishes standalone, master, and slave PHY PLL use cases.
- `struct msm_dsi_phy_shared_timings` carries PHY-computed clock pre/post values and byte-interface divider behavior.
- `struct msm_dsi_phy_clk_request` carries bit clock and escape clock rates requested by the host.
- The header declares manager bridge/command APIs, host power/clock/command/modeset APIs, and PHY lifecycle/control APIs.

## Control Flow

The header coordinates call direction between files rather than implementing flow. `dsi.c` allocates `struct msm_dsi` and calls host, manager, and PHY helpers. `dsi_manager.c` sequences host and PHY calls using the declared APIs. `dsi_host.c` implements most host functions and calls back into manager command synchronization. PHY implementation files provide the declared PHY registration and power functions.

## Dependencies

The header includes Linux OF/platform declarations, DRM bridge/CRTC/MIPI DSI declarations, MSM driver declarations, and display snapshot declarations. It assumes internal users are built inside the MSM DRM driver.

## Integration Points

- MIPI DSI core interacts through the `struct mipi_dsi_host` stored in `struct msm_dsi`.
- DRM modesetting uses manager connector initialization and host mode setup.
- Runtime PM uses `msm_dsi_runtime_suspend()` and `msm_dsi_runtime_resume()` implemented by the host file.
- Bonded DSI logic depends on manager helpers `msm_dsi_is_bonded_dsi()`, `msm_dsi_is_master_dsi()`, and TE source access.
- PHY drivers consume clock requests and provide shared timing values during power-on.

## Risks

- This header exposes many host internals as prototypes; changes must stay synchronized with both `dsi_cfg.c` operation tables and `dsi_manager.c` sequencing.
- `struct msm_dsi` fields are mutable across platform, component, manager, host, and PHY code, so lifetime and locking are mostly external to the header.
- Bonded DSI assumptions are encoded through fixed ids and global manager state, not in this header's types.
- PHY use-case ordering matters: the manager sets use cases before host registration programs PLL source muxing.

## Test/Build Signals

- Compilation verifies cross-file DSI API agreement.
- Runtime validation includes standalone and bonded host registration, PHY enable/disable, command transfers, mode set, DSC queries, wide-bus queries, and snapshots.
- Header changes should be tested against both DSI v2 and 6G host operation tables.
