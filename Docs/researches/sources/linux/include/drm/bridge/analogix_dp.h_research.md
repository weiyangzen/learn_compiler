# Research: sources/linux/include/drm/bridge/analogix_dp.h

## Purpose
This header declares the Analogix DisplayPort bridge platform interface used by DRM bridge drivers and SoC glue code.

## Important APIs and Data Structures
`enum analogix_dp_devtype` identifies supported integration variants and `is_rockchip()` classifies Rockchip types. `struct analogix_dp_plat_data` carries encoder, connector, panel, HPD, PHY, power, and SoC callback data. APIs create, bind, unbind, suspend, resume, start/stop CRC, access AUX data, and retrieve the DP AUX channel.

## Control Flow
SoC glue fills platform data, calls `analogix_dp_bind()` during component bind, and later uses suspend/resume hooks for power management. AUX and CRC helpers expose debug/test and DP sideband access.

## Dependencies
The header depends on DRM CRTC types and forward declarations for DP AUX and Analogix device structures.

## Integration Points
Rockchip, Exynos, and other Analogix DP integrations use this shared bridge layer to connect encoder, connector, panel, PHY, and AUX handling into DRM.

## Risks
Platform callback omissions can break HPD, power sequencing, or link training. Device type checks must match SoC-specific register behavior. AUX lifetime must remain valid for connector and bridge users.

## Test and Build Signals
Signals include bridge driver builds, DRM component bind/unbind, DP link training, suspend/resume display recovery, AUX transactions, and CRC capture tests where supported.
