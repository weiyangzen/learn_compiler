# Research: sources/linux/arch/arm/mach-davinci/Makefile

## Purpose
This Makefile selects which `mach-davinci` objects Kbuild should compile for the configured kernel image.

## Important APIs/Data Structures
Primary build mappings: `obj-y` -> `:= common.o sram.o devices-da8xx.o`, `obj-$(CONFIG_DAVINCI_MUX)` -> `+= mux.o`, `obj-$(CONFIG_ARCH_DAVINCI_DA850)` -> `+= da850.o pdata-quirks.o`, `obj-y` -> `+= da8xx-dt.o`, `obj-$(CONFIG_HAVE_CLK)` -> `+= pm_domain.o`, `obj-$(CONFIG_ARCH_DAVINCI_DA850)` -> `+= pm.o sleep.o`.
There are no runtime APIs here; the interface is the object list presented to Kbuild.

## Control Flow
Build flow is conditional: when `obj-y` is active, Kbuild adds `:= common.o sram.o devices-da8xx.o`; when `obj-$(CONFIG_DAVINCI_MUX)` is active, Kbuild adds `+= mux.o`; when `obj-$(CONFIG_ARCH_DAVINCI_DA850)` is active, Kbuild adds `+= da850.o pdata-quirks.o`; when `obj-y` is active, Kbuild adds `+= da8xx-dt.o`. This controls whether the machine objects participate in the final image.

## Dependencies
Build dependencies come from the Kbuild symbols referenced on the left-hand side of object assignments and any conditional blocks in the file.

## Integration Points
Its integration point is Kbuild object selection, which determines which board, SMP, PM, or helper objects are linked into the architecture image.

## Risks
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.
- Incorrect object-condition wiring can hide required code behind the wrong config symbol or pull unsupported combinations into the image.

## Test/Build Signals
Build signal: Kbuild compiles the object mappings declared here when the corresponding config symbols resolve to `y` or `m`.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
