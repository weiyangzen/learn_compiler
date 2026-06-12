# Research: sources/linux/drivers/usb/gadget/udc/aspeed-vhub/Kconfig

## Purpose

`aspeed-vhub/Kconfig` declares the Kconfig symbol for the Aspeed virtual hub USB gadget controller driver.

## Important APIs and Data Structures

The single symbol is `USB_ASPEED_VHUB`, a tristate option named "Aspeed vHub UDC driver". It depends on `ARCH_ASPEED || COMPILE_TEST` and `USB_LIBCOMPOSITE`.

## Control Flow

When enabled, kbuild includes the `aspeed-vhub/` subdirectory through the parent UDC Makefile and builds the vHub driver as built-in or module according to the tristate value.

## Dependencies

The architecture/compile-test dependency gates platform availability. The libcomposite dependency reflects that each vHub downstream port is registered as a gadget UDC for composite gadget drivers.

## Integration Points

The symbol is sourced by `drivers/usb/gadget/udc/Kconfig` and consumed by both the parent UDC Makefile and the local Aspeed vHub Makefile.

## Risks

Missing dependencies could expose the driver without required composite support or platform infrastructure. The help text identifies AST2400, AST2500, and AST2600 families, while the C match table also includes AST2700, so documentation can lag code.

## Test and Build Signals

Build with `CONFIG_USB_ASPEED_VHUB=y` and `m`, plus `COMPILE_TEST`. Confirm the parent Makefile descends into the directory and the local composite object links all vHub sources.
