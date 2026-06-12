# Research: sources/linux/include/dt-bindings/mfd/st-lpc.h

## Purpose
Defines operating mode constants for ST LPC multifunction bindings.

## Important APIs/Data Structures
The file exports `ST_LPC_MODE_RTC`, `ST_LPC_MODE_WDT`, and `ST_LPC_MODE_CLKSRC`.

## Control Flow
A DT node selects one mode and the ST LPC driver binds/configures the block as an RTC, watchdog, or clock source.

## Dependencies
Self-contained; depends on the ST LPC hardware block sharing one register interface across multiple functions.

## Integration Points
Integrated by ST platform DTS descriptions and by the RTC, watchdog, or clocksource driver path chosen for the LPC instance.

## Risks
The modes are mutually exclusive. A board description that selects the wrong mode can compile but prevent the intended subsystem from probing.

## Test/Build Signals
Signals include DT validation, successful probe of the selected LPC function, and expected RTC, watchdog, or clocksource registration.
