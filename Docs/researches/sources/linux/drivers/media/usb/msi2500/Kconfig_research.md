# Research: sources/linux/drivers/media/usb/msi2500/Kconfig

## Purpose
Defines the build-time configuration for the Mirics MSi2500/MSi3101 SDR USB driver.

## Important APIs/Data Structures
- `config USB_MSI2500` is a tristate option labeled `Mirics MSi2500`.
- It depends on `VIDEO_DEV && SPI`.
- It selects `VIDEOBUF2_VMALLOC` and `MEDIA_TUNER_MSI001`, reflecting the driver's vb2 memory backend and SPI-attached tuner subdevice.

## Control Flow
If selected, kbuild includes `msi2500.o` through the sibling Makefile. The selected tuner dependency allows probe to create an `msi001` V4L2 subdevice over the SPI controller exposed by the USB bridge.

## Dependencies
Direct dependencies are V4L2 video device support and SPI controller support. Selected dependencies cover vmalloc-backed vb2 buffers and the MSi001 tuner.

## Integration Points
Feeds `CONFIG_USB_MSI2500` into `drivers/media/usb/msi2500/Makefile` and ensures supporting media components are enabled before the driver builds.

## Risks
If SPI support is disabled the device cannot be built even though the physical transport is USB, because the driver models the RF tuner as an SPI child. Missing selected tuner support would break probe-time subdevice creation.

## Test/Build Signals
`CONFIG_USB_MSI2500=m` should produce `msi2500.ko`; `y` should build it in. Kconfig should automatically enable the vmalloc vb2 backend and MSi001 tuner.
