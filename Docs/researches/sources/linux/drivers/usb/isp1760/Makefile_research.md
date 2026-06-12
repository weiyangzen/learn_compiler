# Research: sources/linux/drivers/usb/isp1760/Makefile

## Purpose
Defines how the ISP1760 driver is linked from common core/interface code plus optional host-controller and gadget-controller components.

## Important APIs/Data Structures
`isp1760-y` always includes `isp1760-core.o` and `isp1760-if.o`. `isp1760-$(CONFIG_USB_ISP1760_HCD)` adds `isp1760-hcd.o`, while `isp1760-$(CONFIG_USB_ISP1761_UDC)` adds `isp1760-udc.o`. `obj-$(CONFIG_USB_ISP1760)` emits the final `isp1760.o` object or module.

## Control Flow
Kbuild evaluates the top-level ISP1760 symbol, then appends optional objects according to the role symbols selected by Kconfig. All selected objects link into a single driver module/built-in object.

## Dependencies
Depends on Kconfig symbols from the sibling `Kconfig` file. Source-level dependencies include the USB core, HCD APIs, gadget APIs, regmap MMIO, platform bus, and optional PCI support.

## Integration Points
Connects `isp1760-if.c` bus glue and `isp1760-core.c` registration to optional host and UDC backends. The core's stub functions in headers allow the common objects to compile even when a role object is omitted.

## Risks
If role symbols and object inclusion diverge, the final object could miss `isp1760_hcd_register()` or `isp1760_udc_register()` implementations. Because all parts link into one module, duplicate global symbols or missing stubs would fail at build time.

## Test/Build Signals
Build output should produce one `isp1760` object. Host builds should include `isp1760-hcd.o`; gadget builds should include `isp1760-udc.o`; dual-role builds should include both.
