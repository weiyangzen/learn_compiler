# Research: sources/linux/include/linux/mfd/janz.h

## Purpose
This header defines platform data and onboard register layout for Janz CMOD-IO style MFD hardware.

## Important APIs/Data Structures
`struct janz_platform_data` supplies per-board module number, IRQ, and base address/resource information to child devices. `struct janz_cmodio_onboard_regs` describes the small onboard register block used for interrupt/status/control access.

## Control Flow
The parent driver uses platform data to map board resources and pass module metadata to children. Child drivers use the onboard register layout to interpret device-specific status and interrupt controls.

## Dependencies
The file relies on kernel platform/resource types from including code. It does not declare functions.

## Integration Points
Janz MFD parent and child drivers share this header for consistent platform-data format and register structure. Board files or platform setup code populate `janz_platform_data`.

## Risks
Incorrect platform data can map the wrong resource or IRQ to a module. The packed onboard register layout must match hardware byte ordering and padding expectations; any compiler-visible layout change would break MMIO interpretation.

## Test/Build Signals
Build signal is compilation of Janz parent/child drivers. Runtime signals include successful resource mapping, correct module identification, interrupt delivery on the supplied IRQ, and sane reads from onboard status/control registers.
