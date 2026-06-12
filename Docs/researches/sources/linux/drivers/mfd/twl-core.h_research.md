# Research: sources/linux/drivers/mfd/twl-core.h

## Purpose
This private header declares the IRQ initialization and teardown hooks used by `twl-core.c` to connect TWL4030-class and TWL6030-class interrupt controllers.

## Important APIs/Data Structures
The header declares `twl6030_init_irq()`, `twl6030_exit_irq()`, `twl4030_init_irq()`, `twl4030_exit_irq()`, and `twl4030_init_chip_irq()`. It has only an include guard and no data structures.

## Control Flow
There is no executable control flow in the header. The declared functions are called from the TWL core probe/remove path: probe selects the appropriate class initialization based on the detected chip, and remove calls the corresponding exit function.

## Dependencies
The declarations require `struct device` to be visible from including translation units. The implementation for TWL4030 is in `twl4030-irq.c`; TWL6030 implementations are outside this listed subset but are referenced by the same core file.

## Integration Points
This header is the local coupling layer between `twl-core.c` and class-specific IRQ code. It avoids exporting these initialization functions as public MFD APIs while still allowing separate source files to share prototypes.

## Risks
Because this is a private header, declarations must stay synchronized with the implementing files. Missing TWL6030 implementation at link time would break builds that include TWL6030 support. There is no conditional compilation around the prototypes here.

## Test/Build Signals
Build signals are compiler and linker validation that the prototypes match implementations. Runtime signals are indirect: successful TWL core probe calls into the matching IRQ init function and remove calls the exit function without unresolved symbols or signature mismatches.
