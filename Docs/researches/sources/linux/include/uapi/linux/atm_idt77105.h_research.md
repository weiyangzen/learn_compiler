# Research: sources/linux/include/uapi/linux/atm_idt77105.h

## Purpose
`atm_idt77105.h` defines userspace statistics access for the IDT77105 ATM PHY.

## Important APIs/Data Structures
`struct idt77105_stats` contains symbol error, TX cell, RX cell, RX HEC error, and RX idle-cell counters. Ioctls `IDT77105_GETSTAT` and `IDT77105_GETSTATZ` retrieve statistics, with the latter also zeroing counters.

## Control Flow
Userspace issues the PHY private ioctl through `atmif_sioc`, receives `idt77105_stats`, and optionally resets the counters with the zeroing variant.

## Dependencies
The header includes `linux/atmdev.h`, which provides `atmif_sioc` and ATM ioctl support.

## Integration Points
It integrates PHY-level diagnostics with ATM network management tools.

## Risks
Counter widths are `int`, so long-running high-rate links may wrap. Zeroing stats is observable and can affect other monitoring tools.

## Test/Build Signals
Signals include UAPI compilation, stats retrieval on IDT77105-backed devices, zeroing behavior checks, and unsupported-device rejection.
