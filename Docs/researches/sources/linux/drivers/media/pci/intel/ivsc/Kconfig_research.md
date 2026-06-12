# Research: sources/linux/drivers/media/pci/intel/ivsc/Kconfig

## Purpose
This Kconfig entry defines the `INTEL_VSC` option for Intel Visual Sensing Controller support. It documents that IVSC support is split into ACE and CSI MEI client drivers.

## Important APIs/Data Structures
The relevant build symbol is `CONFIG_INTEL_VSC`, a tristate option named "Intel Visual Sensing Controller". It selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, and `V4L2_FWNODE`.

## Control Flow
When enabled, the build includes both IVSC modules. The help text describes ACE as the camera ownership controller and CSI as the CSI-2 routing and configuration controller.

## Dependencies
The option depends on `INTEL_MEI`, `ACPI`, and `VIDEO_DEV`. It also has a compatibility dependency allowing operation with or without `IPU_BRIDGE`.

## Integration Points
The Makefile maps this symbol to `ivsc-csi.o` and `ivsc-ace.o`. Runtime integration is with MEI client devices, ACPI/fwnode camera descriptions, media controller, and V4L2 subdevice APIs.

## Risks
Disabling this option removes both ACE and CSI pieces, so systems requiring IVSC camera ownership switching or CSI routing will not expose the expected camera path. Missing selected V4L2/media dependencies would break compilation of the MEI client drivers.

## Test/Build Signals
Configuration signals include `CONFIG_INTEL_VSC=m` or `y` producing `ivsc-ace` and `ivsc-csi`. Runtime signals include MEI UUID driver binding and V4L2 subdevice creation for the CSI bridge.
