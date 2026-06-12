# Research: sources/linux/drivers/usb/gadget/udc/aspeed-vhub/Makefile

## Purpose

`aspeed-vhub/Makefile` defines the kbuild object composition for the Aspeed vHub UDC driver.

## Important APIs and Data Structures

The file maps `CONFIG_USB_ASPEED_VHUB` to `aspeed-vhub.o` and composes that object from `core.o`, `ep0.o`, `epn.o`, `dev.o`, and `hub.o`.

## Control Flow

When the config symbol is enabled, kbuild compiles each member object and links them into the single `aspeed-vhub` module or built-in object.

## Dependencies

It depends on the Kconfig symbol declared in the same directory and selected from the parent UDC build.

## Integration Points

The object composition matches the driver's functional split: top-level platform/IRQ support in `core.o`, endpoint-zero support in `ep0.o`, generic endpoint support in `epn.o`, per-port gadget support in `dev.o`, and virtual hub emulation in `hub.o`.

## Risks

Leaving a source file out of `aspeed-vhub-y` causes unresolved symbols or missing behavior. Adding new vHub source files requires updating this list.

## Test and Build Signals

Build `CONFIG_USB_ASPEED_VHUB` as built-in and module. Link success confirms all cross-file symbols are present. Runtime tests need the full object because probe, hub, port, EP0, and generic endpoint code are all required.
