# Research: sources/linux/include/dt-bindings/mfd/st,stpmic1.h

## Purpose
Provides STPMIC1 PMIC interrupt numbers and buck mode constants for DT bindings.

## Important APIs/Data Structures
Definitions include `IT_*` IRQ indices for power key, wakeup, VBUS/OTG, SWOUT, current-limit, over-current, thermal warning, VIN-low, and switch input events, plus normal and low-power buck modes.

## Control Flow
DTS interrupt specifiers and regulator mode properties expand to these values; STPMIC1 MFD, interrupt, and regulator drivers map them to PMIC register fields.

## Dependencies
Self-contained; values mirror STPMIC1 interrupt and buck-mode encodings.

## Integration Points
Used by STM32MP board PMIC nodes, child IRQ consumers, regulator configuration, and suspend or low-power state descriptions.

## Risks
IRQ numbering has gaps and grouped banks, so assuming a fully dense semantic list can misroute events. Buck low-power mode value is `2`, not `1`.

## Test/Build Signals
Signals include PMIC IRQ domain registration, regulator mode programming, and correct event delivery for power key, thermal, and over-current conditions.
