# Research: sources/linux/drivers/media/pci/intel/Kconfig

## Purpose
This Kconfig file organizes Intel media PCI options and defines the shared Intel IPU bridge helper.

## Important APIs/Data Structures
It sources `ipu3/Kconfig`, `ipu6/Kconfig`, and `ivsc/Kconfig`, then defines `CONFIG_IPU_BRIDGE` as a tristate "Intel IPU Bridge" helper. The bridge depends on ACPI and I2C.

## Control Flow
Kconfig first includes child driver menus, then exposes the bridge option. The help text explains it is a helper library for Intel IPU drivers on systems shipped with Windows and is used by ipu3-cio2 and atomisp.

## Dependencies
ACPI is required because `ipu-bridge.c` parses ACPI SSDB and _PLD data and attaches software nodes to ACPI companions. I2C is required for sensor and VCM instantiation paths.

## Integration Points
The Intel Makefile builds `ipu-bridge.o` from `CONFIG_IPU_BRIDGE`. IPU3 CIO2 has a dependency expression allowing bridge-enabled or bridge-disabled builds.

## Risks
The child Kconfig sources mean unavailable or broken subdirectories can affect menu parsing. If `IPU_BRIDGE` is modular while consumers are built-in, symbol availability and namespace imports must be handled by consumers.

## Test/Build Signals
Kconfig parsing, visibility of Intel IPU options, and successful builds of IPU bridge consumers are the main signals.
