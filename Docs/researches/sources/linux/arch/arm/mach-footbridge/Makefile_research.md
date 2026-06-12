# Research: sources/linux/arch/arm/mach-footbridge/Makefile

## Purpose
This Makefile selects which `mach-footbridge` objects Kbuild should compile for the configured kernel image.

## Important APIs/Data Structures
Primary build mappings: `obj-y` -> `:= common.o isa-irq.o isa.o isa-rtc.o dma-isa.o`, `pci-y			+=` -> `dc21285.o`, `pci-$(CONFIG_ARCH_EBSA285) +=` -> `ebsa285-pci.o`, `pci-$(CONFIG_ARCH_NETWINDER) +=` -> `netwinder-pci.o`, `obj-$(CONFIG_ARCH_EBSA285)` -> `+= ebsa285.o dc21285-timer.o`, `obj-$(CONFIG_ARCH_NETWINDER)` -> `+= netwinder-hw.o isa-timer.o`, `obj-$(CONFIG_PCI)` -> `+=$(pci-y)`.
There are no runtime APIs here; the interface is the object list presented to Kbuild.

## Control Flow
Build flow is conditional: when `obj-y` is active, Kbuild adds `:= common.o isa-irq.o isa.o isa-rtc.o dma-isa.o`; when `pci-y			+=` is active, Kbuild adds `dc21285.o`; when `pci-$(CONFIG_ARCH_EBSA285) +=` is active, Kbuild adds `ebsa285-pci.o`; when `pci-$(CONFIG_ARCH_NETWINDER) +=` is active, Kbuild adds `netwinder-pci.o`. This controls whether the machine objects participate in the final image.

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
