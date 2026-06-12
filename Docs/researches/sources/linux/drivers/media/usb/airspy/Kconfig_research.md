# Research: sources/linux/drivers/media/usb/airspy/Kconfig

## Purpose
Defines the Kconfig option for the AirSpy USB software-defined radio V4L2 driver.

## Important APIs/Data Structures
The symbol is `USB_AIRSPY`, a tristate labeled "AirSpy". It depends on `VIDEO_DEV` and selects `VIDEOBUF2_VMALLOC`.

## Control Flow
When visible through the parent USB SDR menu, selecting `USB_AIRSPY` as built-in or module enables the driver and ensures the vmalloc videobuf2 memory backend is selected. Help text states that module builds produce `airspy`.

## Dependencies
Depends on V4L2 core support through `VIDEO_DEV` and videobuf2 vmalloc support. Parent visibility also depends on USB media and SDR support from the top-level USB media Kconfig.

## Integration Points
`drivers/media/usb/Makefile` descends into `airspy/` when `CONFIG_USB_AIRSPY` is enabled, and the local Makefile builds `airspy.o`.

## Risks
The local dependency is only `VIDEO_DEV`; parent menus provide SDR and USB context. If sourced elsewhere, additional guards might be needed. Selecting vmalloc buffer support increases build footprint but is required by the driver.

## Test/Build Signals
Kconfig validation should confirm `USB_AIRSPY` appears under SDR USB devices and can be set to `m`. Build validation should confirm `airspy.o` is produced and `VIDEOBUF2_VMALLOC` is selected.
