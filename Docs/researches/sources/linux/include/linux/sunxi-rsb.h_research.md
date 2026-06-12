# Research: sources/linux/include/linux/sunxi-rsb.h

## Purpose
Defines the Allwinner Reduced Serial Bus client device/driver interface and managed regmap creation helper.

## Important APIs/data structures
`struct sunxi_rsb_device`, `to_sunxi_rsb_device()`, drvdata helpers, `struct sunxi_rsb_driver`, `to_sunxi_rsb_driver()`, `sunxi_rsb_driver_register()`, `sunxi_rsb_driver_unregister()`, `module_sunxi_rsb_driver()`, `__devm_regmap_init_sunxi_rsb()`, and `devm_regmap_init_sunxi_rsb()` are central.

## Control flow
Client drivers register a `sunxi_rsb_driver`, probe receives a runtime-addressed RSB device, optional driver data is stored on the embedded device, and register access is typically routed through a devm-managed regmap.

## Dependencies
Depends on the device model, regmap, module driver macros, lockdep key wrapping, and Allwinner RSB controller code.

## Integration points
Used by PMIC and peripheral drivers attached to Allwinner RSB buses.

## Risks
Runtime address and hardware address must match controller assignment. Regmap configuration must reflect device register width and locking. Driver unregister should handle NULL only as this helper does.

## Test/build signals
Allwinner RSB controller/client builds, device-tree enumeration, PMIC register access through regmap, probe/remove tests, and lockdep around regmap locking are useful signals.
