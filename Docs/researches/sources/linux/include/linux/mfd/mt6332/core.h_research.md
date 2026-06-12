# Research: sources/linux/include/linux/mfd/mt6332/core.h

## Purpose
This MT6332 core header defines interrupt numbers and group-size metadata for the MT6332 PMIC IRQ controller.

## Important APIs/Data Structures
`enum mt6332_irq_status_numbers` covers charger completion/faults, thermal and OTG faults, flash faults, over-voltage, battery/charger plug events, BC1.1 timeout, fuel-gauge and speaker events, BIF, WLED over-current, regulator over-current groups, and the sentinel `MT6332_IRQ_STATUS_NR`. Group macros define bases and bit counts for `CON0` through `CON3`.

## Control Flow
The IRQ controller uses `MT6332_IRQ_CON*_BASE` and `MT6332_IRQ_CON*_BITS` to map status/control registers into Linux IRQ descriptors. Child drivers request the resulting IRQs for charger, flash, thermal, fuel-gauge, WLED, and regulator events.

## Dependencies
The header has no includes. It depends on the MT6332 register map and MediaTek PMIC IRQ code for register offsets and top-level handling.

## Integration Points
Integration points include the MT6332 MFD core, charger/power-supply, flash/WLED, thermal, battery/fuel-gauge, speaker, BIF, and regulator over-current child drivers.

## Risks
The enum has explicit gaps at 13, 16, 23, 32, 45, and 48 to match hardware grouping. Group bit-count macros must account for these gaps correctly; dense array assumptions can mis-map interrupts. Flash VLED and regulator events are close to group boundaries and need careful mask alignment.

## Test/Build Signals
Build signals are successful compilation of MT6332 IRQ tables and children. Runtime signals include the expected number of IRQ descriptors per group, correct charger/flash/fuel-gauge interrupt delivery, and regulator over-current events starting at the declared group base.
