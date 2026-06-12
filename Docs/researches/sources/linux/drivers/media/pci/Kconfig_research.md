# Research: sources/linux/drivers/media/pci/Kconfig

## Purpose
This Kconfig file groups PCI/PCIe media adapter options. It gates the PCI media menu, sources camera, analog, hybrid, digital-TV, and Intel submenus, and defines a sample skeleton PCI V4L2 driver option.

## Important APIs/Data Structures
- `menuconfig MEDIA_PCI_SUPPORT` appears only under `if PCI` and controls PCI media adapter visibility.
- Conditional `source` blocks include subdriver Kconfig files based on `MEDIA_CAMERA_SUPPORT`, `MEDIA_ANALOG_TV_SUPPORT`, and `MEDIA_DIGITAL_TV_SUPPORT`.
- `config VIDEO_PCI_SKELETON` is a sample/reference driver option depending on `SAMPLES`, `MEDIA_TEST_SUPPORT`, `PCI`, and `VIDEO_DEV`, selecting vb2 memory helpers.

## Control Flow
There is no runtime control flow. Kconfig conditions decide which menus and driver symbols users can see and select.

## Dependencies
- Requires global `PCI` support.
- Submenus depend on the broader media feature category symbols.
- The skeleton driver depends on sample/test support and V4L2 video device support.

## Integration Points
- Connects many PCI media driver families into the top-level media configuration.
- Sources `drivers/media/pci/b2c2/Kconfig` when digital TV PCI support is enabled.
- Provides a reference PCI V4L2 driver option for developers.

## Risks
- Incorrect category gating can hide drivers even when their low-level dependencies are available.
- Sourced Kconfig files must remain synchronized with Makefile subdirectory descent.
- The skeleton driver is for development and should remain gated behind samples/test support.

## Test/Build Signals
- Kconfig visibility tests should toggle camera, analog TV, digital TV, and test support and verify expected submenus appear.
- Build coverage should include `MEDIA_PCI_SUPPORT=y` with representative PCI capture, analog, hybrid, and digital drivers enabled.
