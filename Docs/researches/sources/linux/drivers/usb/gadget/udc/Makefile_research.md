# Research: sources/linux/drivers/usb/gadget/udc/Makefile

## Purpose

`udc/Makefile` maps USB gadget UDC Kconfig symbols to kernel objects and subdirectories. It is the build glue for the gadget controller layer.

## Important APIs and Data Structures

This is kbuild metadata. `udc-core-y` builds `core.o` and `trace.o`, with a special include path for `trace.o`. `obj-$(CONFIG_USB_GADGET)` includes `udc-core.o`. Each controller symbol maps to one object or directory, including `amd5536udc_pci.o`, `snps_udc_core.o`, `aspeed-vhub/`, `bdc/`, and `cdns2/`.

## Control Flow

During kbuild evaluation, enabled Kconfig symbols append their objects to `obj-y` or `obj-m`. Composite objects such as `fsl_usb2_udc-y := fsl_udc_core.o` are built from listed members. Subdirectories are descended into only when their config symbol is enabled.

## Dependencies

The Makefile depends on Kconfig symbols from `udc/Kconfig` and sourced child Kconfigs. It also depends on trace header include behavior through `CFLAGS_trace.o := -I$(src)`.

## Integration Points

It integrates the generic UDC core with all controller drivers. Selected objects register UDCs with the USB gadget core, making them available to legacy gadgets, configfs gadgets, and raw gadget.

## Risks

Kconfig/Makefile mismatches cause selected drivers not to build or stale objects to build unexpectedly. Module naming in help text should match object names. Shared-core objects such as `snps_udc_core.o` must be selected whenever dependent platform/PCI wrappers require them.

## Test and Build Signals

Run targeted builds for changed symbols and broad `allmodconfig` coverage. Confirm `CONFIG_USB_GADGET` always builds `udc-core.o`, child directory symbols descend correctly, and no object name is orphaned from Kconfig.
