# Research: sources/linux/arch/parisc/include/asm/pdc_chassis.h

## Purpose
Architecture header that defines PARISC chassis display/log/event protocol constants and firmware data structures.

## Important APIs/Data Structures
Primary exported declarations: `pdc_chassis_send_status`, `parisc_pdc_chassis_init`. Important macros/constants: `PDC_CHASSIS_DIRECT_BSTART`, `PDC_CHASSIS_DIRECT_BCOMPLETE`, `PDC_CHASSIS_DIRECT_SHUTDOWN`, `PDC_CHASSIS_DIRECT_PANIC`, `PDC_CHASSIS_DIRECT_HPMC`, `PDC_CHASSIS_DIRECT_LPMC`, `PDC_CHASSIS_DIRECT_DUMP`, `PDC_CHASSIS_DIRECT_OOPS`, `PDC_CHASSIS_DISP_DATA`, `PDC_CHASSIS_LED_RUN_OFF`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Inline assembly and memory-order assumptions must stay consistent with the hardware model and compiler behavior.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
