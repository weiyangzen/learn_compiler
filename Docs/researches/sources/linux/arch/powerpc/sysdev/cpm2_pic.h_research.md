# Research: sources/linux/arch/powerpc/sysdev/cpm2_pic.h

## Purpose
Provides the small public interface for the CPM2 PIC implementation.

## Important APIs/Data Structures
Declares `cpm2_get_irq()` and `cpm2_pic_init(struct device_node *)`.

## Control Flow
No runtime logic; consumers include the header to call initialization and IRQ-fetch routines implemented in `cpm2_pic.c`.

## Dependencies
Relies on `struct device_node` being visible at include sites and on the CPM2 PIC implementation exporting matching symbols.

## Integration Points
Used by platform interrupt setup code and architecture IRQ dispatch code for CPM2 systems.

## Risks
This header is minimal, so interface drift is the main risk: any signature change in `cpm2_pic.c` must be mirrored here.

## Test/Build Signals
Build success means include sites can resolve both declarations and the linker finds the definitions in `cpm2_pic.c`.
