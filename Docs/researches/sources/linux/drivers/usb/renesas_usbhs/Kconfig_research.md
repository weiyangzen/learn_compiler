# Research: sources/linux/drivers/usb/renesas_usbhs/Kconfig

## Purpose

This Kconfig file declares the top-level build option for the Renesas USBHS controller driver. It makes the driver selectable as built-in or module and documents the controller as a full/high-speed USB 2.0 host/peripheral block with endpoint zero and multiple configurable endpoints.

## Important APIs/Data Structures

The sole symbol is `USB_RENESAS_USBHS`, a tristate option labeled `Renesas USBHS controller`. Its dependencies are `USB_GADGET`, Renesas/SuperH architecture support or `COMPILE_TEST`, and an extcon dependency expression that prevents building the driver into the kernel when EXTCON is only available as a module.

## Control Flow

Kconfig evaluation exposes the option only when all dependencies are met. Selecting `y` links the driver statically, and selecting `m` builds a `renesas_usbhs` module through the Makefile.

## Dependencies

The symbol depends on gadget support even though the implementation can optionally include host support, because this driver family is rooted in USBHS dual-role/peripheral functionality. The architecture guard limits normal visibility to supported SoCs while preserving build-test coverage.

## Integration Points

`Makefile` consumes `CONFIG_USB_RENESAS_USBHS` to build `renesas_usbhs.o`. Other configuration symbols outside this file, such as `CONFIG_USB_RENESAS_USBHS_HCD` and `CONFIG_USB_RENESAS_USBHS_UDC`, control whether host and gadget submodules are linked.

## Risks

The explicit `USB_GADGET` dependency can surprise host-only users if they expect the HCD part alone to build. The extcon dependency expression is important for link correctness; changing it can permit built-in USBHS code to call modular extcon code. The help text describes the module name but not the optional host/gadget submodule split.

## Test/Build Signals

Build validation is primarily configuration based: `CONFIG_USB_RENESAS_USBHS=y` should link the core objects into the kernel, and `=m` should produce `renesas_usbhs.ko`. `COMPILE_TEST` should expose the option outside Renesas/SuperH architectures when the other dependencies are satisfied.
