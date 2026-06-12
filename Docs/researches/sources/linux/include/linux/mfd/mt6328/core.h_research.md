# Research: sources/linux/include/linux/mfd/mt6328/core.h

## Purpose
This MT6328 core header defines interrupt-status numbers for the MT6328 PMIC MFD IRQ controller and child-device IRQ consumers.

## Important APIs/Data Structures
`enum mt6328_irq_status_numbers` names interrupts for power/home key press and release, thermal, battery, RTC, audio, accessory detection, low-battery, regulator over-current groups, battery 2 thresholds, AUXADC impedance, over-voltage, charger detection, fuel-gauge thresholds, speaker faults, and related status sources.

## Control Flow
The header has no runtime logic. The MFD IRQ implementation maps hardware status registers into these enum numbers, and child drivers consume those IRQs for key, charger, RTC, audio, accessory-detect, regulator, and battery events.

## Dependencies
There are no includes. The enum depends on the wider MT6328 register definitions and MediaTek PMIC IRQ code to give meaning to the numeric positions.

## Integration Points
Integration is with MT6328 IRQ table generation, the MT6328 register map, input-key child devices, charger/power-supply code, regulator over-current reporting, audio/accessory detection, RTC, AUXADC, and fuel-gauge related code.

## Risks
The enum uses explicit offsets at 16 and 32 for hardware status grouping. Code that assumes dense zero-based numbering without considering gaps may mis-size masks or arrays. The header guard closing comment names MT6323, which is cosmetic but can confuse manual review.

## Test/Build Signals
Build signals are successful compilation of MT6328 MFD IRQ users. Runtime signals include correct registration and delivery of key, charger, RTC, regulator over-current, and fuel-gauge interrupts with offsets matching the status register groups.
