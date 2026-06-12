# Research: sources/linux/arch/parisc/include/asm/eisa_bus.h

## Purpose
Small header for PARISC EISA bus support declarations.

## Important APIs/Data Structures
Named structures: `struct resource`. Primary exported declarations: `eisa_make_irq_level`, `eisa_make_irq_edge`, `eisa_eeprom_init`. Important macros/constants: `ASM_EISA_H`.

## Control Flow
No algorithmic flow; it exposes the bus-facing constants or prototypes required by the EISA support code.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Consumed by PARISC platform bus enumeration and EISA device support.

## Risks
Because the interface surface is small, stale declarations can easily go unnoticed until legacy hardware probing is attempted.

## Test/Build Signals
Signals are successful compile of EISA support and correct probe behavior on systems that still expose EISA buses.
