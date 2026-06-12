# Research: sources/linux/include/linux/mfd/mt6323/core.h

## Purpose
This MediaTek MT6323 core header defines the PMIC interrupt-status numbering used by MT6323 MFD IRQ handling and child drivers.

## Important APIs/Data Structures
The sole data contract is `enum MT6323_IRQ_STATUS_numbers`. It assigns interrupt numbers for speaker, battery low/high, watchdog, power key, thermal low/high, VBATON, charger valid/detect/over-voltage, LDO, fuel-charge key, accessory detect, audio, RTC, VPROC, VSYS, VPA, and the sentinel `MT6323_IRQ_STATUS_NR`.

## Control Flow
There is no executable logic. IRQ controller code uses these enum values to map hardware status bits to Linux IRQs, and child drivers request the corresponding IRQ resources by number or name.

## Dependencies
The header has no includes. It depends only on C enum semantics and the broader MediaTek PMIC MFD implementation that consumes the numbering.

## Integration Points
Integration points are MT6323 MFD IRQ tables, child drivers for power key, charger, battery/fuel-gauge, audio, RTC, accessory detection, thermal, and regulator over-current events, plus the MT6323 register map from `mt6323/registers.h`.

## Risks
The enum has a gap where `MT6323_IRQ_STATUS_LDO` starts at 16, reflecting hardware grouping. Sequential iteration must respect the explicit values and sentinel. Renaming or renumbering interrupts would break IRQ table alignment.

## Test/Build Signals
Build signals are successful compilation of MT6323 IRQ tables and child drivers. Runtime signals include the number of registered IRQs matching `MT6323_IRQ_STATUS_NR` and correct delivery of grouped interrupts around the explicit offset at 16.
