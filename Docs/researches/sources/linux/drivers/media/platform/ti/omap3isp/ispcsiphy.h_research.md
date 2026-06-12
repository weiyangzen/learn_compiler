# Research: sources/linux/drivers/media/platform/ti/omap3isp/ispcsiphy.h

## Purpose

`ispcsiphy.h` declares the OMAP3 ISP CSI PHY state and the small API used by receiver modules to acquire, release, initialize, and clean up CSI PHY resources. It is the contract between CSI-2/CCP2 stream control and PHY routing/power management.

## Important APIs/Data Structures

- `struct isp_csiphy` stores the owning ISP device, a mutex for serialized configuration, the associated CSI-2 controller, the PHY regulator, the media entity that currently owns the PHY, register-resource IDs for CSI2 PHY config and CSIPHY registers, and supported data-lane count.
- `omap3isp_csiphy_acquire(struct isp_csiphy *phy, struct media_entity *entity)` powers and configures the PHY for the pipeline that owns `entity`.
- `omap3isp_csiphy_release(struct isp_csiphy *phy)` reverses routing and power state for the current owner.
- `omap3isp_csiphy_init()` and `omap3isp_csiphy_cleanup()` initialize/destroy the PHY state embedded in `struct isp_device`.

## Control Flow

The header enables receiver modules to treat the PHY as an owned resource. CSI-2 and CCP2 stream-start paths acquire it before enabling packet reception; stream-stop paths release it after hardware quiesces. The `entity` field is both an ownership marker and a way for the implementation to recover the active pipeline and external bus configuration.

## Dependencies

The header includes `omap3isp.h` and forward-declares `struct isp_csi2_device` and `struct regulator`. It uses `struct isp_device`, `struct mutex`, and `struct media_entity` through the included OMAP3 ISP and media framework definitions.

## Integration Points

`struct isp_csiphy` instances are embedded in the top-level ISP device as PHY1 and PHY2. `ispcsi2.c` assigns CSI2a/CSI2c to PHY2/PHY1, and `ispccp2.c` can assign CCP2 to a PHY depending on ISP revision. The register-resource fields point into the `ispreg.h` memory-resource map, while `num_data_lanes` must match the hardware constants used by board/sensor configuration.

## Risks

The API assumes the caller has a valid media entity already attached to a pipeline with external bus configuration. Passing a detached entity or releasing after pipeline state has been torn down can make `v4l2_subdev_to_bus_cfg()` fail in the implementation. The single `entity` owner model prevents concurrent sharing but also means any missing release keeps the PHY busy for later streams.

## Test/Build Signals

Compile coverage should validate the struct layout against `ispcsiphy.c`, `ispcsi2.c`, and `ispccp2.c`. Runtime signals include successful mutex initialization, correct regulator-backed acquisition, owner clearing on release, and expected PHY lane limits for PHY1/PHY2 on each supported ISP revision.
