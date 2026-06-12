# Research: sources/linux/drivers/usb/renesas_usbhs/rcar2.c

## Purpose

This file provides R-Car Gen2 platform callbacks and driver parameters for the Renesas USBHS common driver. Its main role is to obtain a generic PHY and use it for hardware power control.

## Important APIs/Data Structures

The exported object is `usbhs_rcar_gen2_plat_info`. Its callbacks are `usbhs_rcar2_hardware_init()`, `usbhs_rcar2_hardware_exit()`, `usbhs_rcar2_power_ctrl()`, and `usbhs_get_id_as_gadget()`. Driver parameters set `has_usb_dmac = 1` and `has_new_pipe_configs = 1`.

## Control Flow

Hardware init checks `CONFIG_GENERIC_PHY`, obtains the `"usb"` PHY with `phy_get()`, and stores it in `priv->phy`. Hardware exit releases that PHY with `phy_put()`. Power control calls `phy_init()` and `phy_power_on()` on enable, and `phy_power_off()` plus `phy_exit()` on disable.

## Dependencies

The file depends on the generic PHY framework, platform devices, the USBHS common private state, and the R-Car Gen2 header declaration.

## Integration Points

`common.c` selects `usbhs_rcar_gen2_plat_info` for R-Car Gen2 compatible strings. Its callbacks are invoked during probe, remove, hotplug power transitions, and non-runtime power control. The generic PHY may be provided by a separate Renesas PHY driver.

## Risks

If `CONFIG_GENERIC_PHY` is unavailable, hardware init returns `-ENXIO`, making the compatible unusable. The power callback returns `-ENODEV` if no PHY was acquired. `phy_init()` success followed by `phy_power_on()` failure does not explicitly call `phy_exit()` in this function, so callers depend on later disable/error cleanup to unwind.

## Test/Build Signals

Build coverage requires generic PHY definitions when this object is compiled. Runtime signals include successful acquisition of the `"usb"` PHY, successful `phy_init()`/`phy_power_on()` on cable start or probe power-on, and balanced `phy_power_off()`/`phy_exit()`/`phy_put()` on stop/remove.
