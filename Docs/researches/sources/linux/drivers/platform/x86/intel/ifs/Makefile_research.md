# Research: sources/linux/drivers/platform/x86/intel/ifs/Makefile

## Purpose
This Makefile builds the Intel In Field Scan driver from its subsystem source files.

## Important APIs/Data Structures
It maps `obj-$(CONFIG_INTEL_IFS)` to `intel_ifs.o` and defines `intel_ifs-y := core.o load.o runtest.o sysfs.o`.

## Control Flow
Kbuild compiles and links the four implementation files into one module or built-in object whenever `CONFIG_INTEL_IFS` is enabled.

## Dependencies
The file depends on the Kconfig symbol and the presence of the four local C files. Header sharing occurs through `ifs.h`.

## Integration Points
The composite object pulls together CPU capability registration (`core.o`), firmware loading (`load.o`), core test execution (`runtest.o`), and sysfs controls (`sysfs.o`).

## Risks
All four pieces are required for a usable driver; omitting one breaks either registration, firmware authentication, execution, or user control. Link order is simple and no conditional per-test object selection is present.

## Test/Build Signals
Successful kbuild produces one `intel_ifs` module containing symbols from all four source files. Missing symbol errors would indicate drift between `ifs.h` declarations and the object list.
