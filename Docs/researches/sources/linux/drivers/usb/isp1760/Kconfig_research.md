# Research: sources/linux/drivers/usb/isp1760/Kconfig

## Purpose
Defines configuration options for the NXP ISP1760/ISP1761/ISP1763 USB controller driver, including host-only, gadget-only, and dual-role build modes.

## Important APIs/Data Structures
`CONFIG_USB_ISP1760` is the top-level tristate and selects `REGMAP_MMIO`. Internal bools `USB_ISP1760_HCD` and `USB_ISP1761_UDC` control whether host and gadget object files are included. The mode choice exposes `USB_ISP1760_HOST_ROLE`, `USB_ISP1760_GADGET_ROLE`, and `USB_ISP1760_DUAL_ROLE`.

## Control Flow
Kconfig first requires either USB host or USB gadget support. When the top-level symbol is enabled, the role choice selects HCD, UDC, or both depending on available USB subsystem settings and defaults to dual role when both subsystems are available.

## Dependencies
Depends on `USB || USB_GADGET`. Host role depends on a compatible `USB` setting, gadget role depends on a compatible `USB_GADGET` setting, and dual role depends on both. The implementation depends on regmap MMIO support through the selected symbol.

## Integration Points
Feeds the local Makefile, which conditionally links `isp1760-hcd.o` and `isp1760-udc.o` into the `isp1760` module. The C headers also use `CONFIG_USB_ISP1760_HCD` and `CONFIG_USB_ISP1761_UDC` to provide real declarations or stub inline functions.

## Risks
The help text states that isochronous transfers and OTG are not supported; enabling dual role does not provide full OTG policy. Misaligned built-in/module settings for `USB` or `USB_GADGET` can hide role choices. HCD/UDC bools are internal and should be selected only through the role choice.

## Test/Build Signals
Build signals are visibility of the mode choice, creation of the `isp1760` module/object, and inclusion or omission of host/gadget objects based on selected role. Runtime role coverage depends on whether probe calls `isp1760_hcd_register()` and/or `isp1760_udc_register()`.
