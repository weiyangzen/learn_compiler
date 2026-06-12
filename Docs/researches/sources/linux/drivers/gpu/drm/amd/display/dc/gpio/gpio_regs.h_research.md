# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/gpio_regs.h

## Purpose
Defines the common register descriptor shape for GPIO MASK, A, EN, and Y registers.

## Important APIs/Data Structures
`struct gpio_registers` stores register offsets plus mask and shift values for MASK, A, EN, and Y accesses.

## Control Flow
No executable logic exists.

## Dependencies
No includes are present; it only relies on fixed-width integer types being available to consumers.

## Integration Points
Embedded in DDC, HPD, and generic descriptor structures so shared GPIO hardware code can manipulate common pin registers.

## Risks
Every higher-level descriptor assumes this field layout. Any change would affect DDC, HPD, generic, and generic GPIO operations together.

## Test/Build Signals
Factory compilation and hardware GPIO open/read/write behavior validate this descriptor contract.
