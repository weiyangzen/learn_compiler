# Research: sources/linux/include/soc/sa1100/pwer.h

## Purpose
This header declares SA-1100 wake-enable helpers for GPIO and system-controller interrupt sources. It is a small SoC-specific power/wakeup interface.

## Important APIs/Data Structures
The two APIs are `sa11x0_gpio_set_wake(unsigned int gpio, unsigned int on)` and `sa11x0_sc_set_wake(unsigned int irq, unsigned int on)`. No structs, enums, or macros beyond the include guard are defined.

## Control Flow
Callers enable or disable wake capability by passing a GPIO or IRQ identifier and an on/off flag. The implementation programs SA-1100 power/wakeup registers elsewhere.

## Dependencies
The header is self-contained and uses only basic C integer types.

## Integration Points
It integrates with SA-1100 GPIO, interrupt, suspend, and platform device code that needs to mark wake sources during system sleep.

## Risks
The APIs accept raw identifiers and a numeric on/off flag, so validation must happen in implementation or callers. Incorrect wake configuration can cause missed wakeups or unwanted resume events.

## Test/Build Signals
Build signals are SA-1100 platform code linking against the helpers. Runtime signals include correct wake from configured GPIO/SC sources and no wake from disabled sources.
