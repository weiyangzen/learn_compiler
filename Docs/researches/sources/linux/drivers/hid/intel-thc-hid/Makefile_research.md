# Research: sources/linux/drivers/hid/intel-thc-hid/Makefile

## Purpose
Defines object composition for Intel THC base, QuickSPI, and QuickI2C kernel modules.

## Important APIs/data structures
Maps `CONFIG_INTEL_THC_HID` to `intel-thc.o`, `CONFIG_INTEL_QUICKSPI` to `intel-quickspi.o`, and `CONFIG_INTEL_QUICKI2C` to `intel-quicki2c.o`. Lists constituent object files for base THC device/DMA/Wake-on-Touch code and protocol-specific PCI/HID/protocol files. Adds `ccflags-y += -I $(src)/intel-thc`.

## Control flow
Kbuild uses selected config symbols to compile and link module objects. The include flag makes shared THC headers available to subdirectories.

## Dependencies
Depends on Kbuild, Kconfig symbols, and source files under `intel-thc`, `intel-quickspi`, and `intel-quicki2c`.

## Integration points
Connects the listed protocol files to the base `intel-thc` helper implementation. Module namespaces later import `INTEL_THC`.

## Risks
Object lists must stay synchronized with source files and exported symbols. The shared include path means protocol code can include base THC headers without relative paths; moving headers requires Makefile updates.

## Test/build signals
Successful module builds for enabled config symbols validate object lists, include paths, and symbol availability.
