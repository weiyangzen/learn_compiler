# Research: sources/linux/include/linux/pcs/pcs-mtk-lynxi.h

## Purpose
Declares the MediaTek LynxI PCS factory interface for phylink users with register-map-backed analog/control registers.

## Important APIs/Data Structures
`mtk_pcs_lynxi_create(struct device *dev, struct fwnode_handle *fwnode, struct regmap *regmap, u32 ana_rgc3)` creates an opaque `struct phylink_pcs`. `mtk_pcs_lynxi_destroy(struct phylink_pcs *pcs)` releases it. The creation parameters bind the PCS to a device, firmware node, regmap, and an `ana_rgc3` register offset or selector.

## Control Flow
A MediaTek Ethernet or platform driver obtains its firmware node and regmap, calls the create helper, and passes the returned PCS into phylink. On driver removal or probe failure after creation, the caller destroys the PCS.

## Dependencies
Includes `linux/phylink.h` for `struct phylink_pcs` and `linux/regmap.h` for `struct regmap`. The `struct device`, `struct fwnode_handle`, and `u32` types are expected through included kernel headers or prior context.

## Integration Points
This header integrates MediaTek LynxI PCS support with phylink, firmware-node discovery, and regmap-based register access. It lets MAC drivers avoid depending on the concrete PCS implementation.

## Risks
The regmap and firmware node must describe the same hardware instance; mismatches can silently configure the wrong PCS registers. The `ana_rgc3` parameter is untyped beyond `u32`, so incorrect offsets or constants are compile-time invisible. Lifetime of the regmap/device must outlive the PCS.

## Test/Build Signals
Build coverage should include the MediaTek MAC/PCS user and configurations with phylink and regmap enabled. Runtime tests should validate successful PCS creation, link setup through phylink, register writes through the provided regmap, probe-failure unwinding, and destroy on removal.
