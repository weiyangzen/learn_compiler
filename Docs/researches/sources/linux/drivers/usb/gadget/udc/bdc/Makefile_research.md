# Research: sources/linux/drivers/usb/gadget/udc/bdc/Makefile

## Purpose
This Makefile defines how the Broadcom BDC USB device controller driver is compiled from its component objects.

## Important APIs and Data Structures
`obj-$(CONFIG_USB_BDC_UDC) += bdc.o` makes `bdc.o` the composite target for the Kconfig symbol. `bdc-y` always includes `bdc_core.o`, `bdc_cmd.o`, `bdc_ep.o`, and `bdc_udc.o`. `bdc_dbg.o` is included only when `CONFIG_USB_GADGET_VERBOSE` is non-empty.

## Control Flow
The kernel build system expands `bdc-y` into the linked object contents for `bdc.o`. Verbose gadget builds add concrete debug helper implementations; non-verbose builds rely on static inline no-op helpers from `bdc_dbg.h`.

## Dependencies
The build depends on `CONFIG_USB_BDC_UDC` and optionally `CONFIG_USB_GADGET_VERBOSE`. Source files share local headers `bdc.h`, `bdc_cmd.h`, `bdc_ep.h`, and `bdc_dbg.h`.

## Integration Points
This Makefile ties together platform/lifecycle code, command submission, endpoint transfer handling, gadget UDC operations, and optional debug dumping into one driver object.

## Risks
Debug helper calls are compiled in throughout the driver, so the conditional object list must stay aligned with the no-op declarations in `bdc_dbg.h`. Adding new source files requires updating `bdc-y`.

## Test and Build Signals
With `CONFIG_USB_BDC_UDC=m`, the output should contain a `bdc` module. With `CONFIG_USB_GADGET_VERBOSE` enabled, symbol resolution should include `bdc_dbg.o`; without it, no unresolved debug symbols should appear because of inline stubs.
