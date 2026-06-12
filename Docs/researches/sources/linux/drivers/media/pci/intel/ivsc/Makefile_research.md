# Research: sources/linux/drivers/media/pci/intel/ivsc/Makefile

## Purpose
This Makefile maps the `CONFIG_INTEL_VSC` build option to the two IVSC MEI client modules.

## Important APIs/Data Structures
`obj-$(CONFIG_INTEL_VSC) += ivsc-csi.o` builds the CSI module from `mei_csi.o`, and `obj-$(CONFIG_INTEL_VSC) += ivsc-ace.o` builds the ACE module from `mei_ace.o`.

## Control Flow
When `CONFIG_INTEL_VSC` is enabled, Kbuild compiles each listed source into a separate module object. The modules are intentionally separate because ACE and CSI bind to distinct MEI client UUIDs.

## Dependencies
Dependencies are inherited from the Kconfig option and from the source files: MEI client bus, ACPI/fwnode support, media controller, and V4L2 subdev APIs.

## Integration Points
The output module names match the Kconfig help text: `ivsc-ace` and `ivsc-csi`. Each module registers a `mei_cl_driver` in its corresponding C file.

## Risks
Because both objects are gated by the same symbol, partial IVSC builds are not represented here. Renaming source files or modules requires synchronizing Kconfig documentation and MEI driver names.

## Test/Build Signals
Build signals are the presence of `ivsc-csi.o` and `ivsc-ace.o` when `CONFIG_INTEL_VSC` is enabled and their absence when disabled.
