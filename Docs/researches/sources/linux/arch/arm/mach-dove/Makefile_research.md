# Research: sources/linux/arch/arm/mach-dove/Makefile

## Purpose
This Makefile selects which `mach-dove` objects Kbuild should compile for the configured kernel image.

## Important APIs/Data Structures
Primary build mappings: `obj-y` -> `+= common.o`, `obj-$(CONFIG_DOVE_LEGACY)` -> `+= irq.o mpp.o`, `obj-$(CONFIG_PCI)` -> `+= pcie.o`, `obj-$(CONFIG_MACH_CM_A510)` -> `+= cm-a510.o`.
There are no runtime APIs here; the interface is the object list presented to Kbuild.

## Control Flow
Build flow is conditional: when `obj-y` is active, Kbuild adds `+= common.o`; when `obj-$(CONFIG_DOVE_LEGACY)` is active, Kbuild adds `+= irq.o mpp.o`; when `obj-$(CONFIG_PCI)` is active, Kbuild adds `+= pcie.o`; when `obj-$(CONFIG_MACH_CM_A510)` is active, Kbuild adds `+= cm-a510.o`. This controls whether the machine objects participate in the final image.

## Dependencies
Build dependencies come from the Kbuild symbols referenced on the left-hand side of object assignments and any conditional blocks in the file.

## Integration Points
Its integration point is Kbuild object selection, which determines which board, SMP, PM, or helper objects are linked into the architecture image.

## Risks
- Incorrect object-condition wiring can hide required code behind the wrong config symbol or pull unsupported combinations into the image.
- Host bridge setup must match hardware windows and interrupt routing exactly or device enumeration and BAR access will malfunction.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Build signal: Kbuild compiles the object mappings declared here when the corresponding config symbols resolve to `y` or `m`.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
