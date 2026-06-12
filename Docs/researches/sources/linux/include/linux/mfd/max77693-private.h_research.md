# Research: sources/linux/include/linux/mfd/max77693-private.h

## Purpose
This private header defines the internal register, bitfield, charger-state, haptic, MUIC, LED/flash, TOPSYS, charger IRQ, and MUIC IRQ contract for MAX77693 MFD support. It is the detailed hardware map used below the public platform-data header.

## Important APIs/Data Structures
`enum max77693_pmic_reg` maps the primary PMIC/charger/flash LED address space, including LED current/timer/boost/status registers, PMIC identity and TOPSYS registers, charger interrupt/details/configuration registers, and Safeout control. LED macros define torch/flash current ranges, timer ranges, enable modes, boost controls, flash voltage range, and flash status/interrupt bits.

Charger macros define defaults, `CHG_INT_OK`, details fields, configuration fields, Safeout masks, and state enums for charging and battery status. `enum max77693_muic_reg` maps the MUIC address space. MUIC masks cover ADC, charger type, over-voltage, manual switch, low-power/ADC/charge-pump/accessory detection, and debounce/control fields. `enum max77693_haptic_reg` maps haptic registers. IRQ source and per-block macros define charger, TOPSYS, flash, and MUIC interrupt bits, with `enum max77693_irq` and `enum max77693_irq_muic` assigning nested IRQ IDs.

## Control Flow
The MFD core uses source interrupt bits to determine which block asserted the shared IRQ, then child IRQ handlers decode LED, TOPSYS, charger, and MUIC status registers. Flash/LED code programs current, timeout, enable, and boost fields. Charger code reads details states and writes charging configuration. MUIC code interprets ADC/charger-type status and switches USB/audio/UART paths. Haptic code uses the haptic register map for motor configuration.

## Dependencies
The header depends on Linux I2C and bit helpers, plus the shared family state from `max77693-common.h` in consumers. Regmap access is expected in implementation files.

## Integration Points
Integration points include flash LED, charger/power-supply, Safeout regulator, TOPSYS thermal/low-system IRQs, MUIC cable detection/path switching, and haptic motor control.

## Risks
The private namespace contains a few spelling-risk signals: `CHG_CNFG_01_PQEN_MAKS` appears to mean MASK, and `MUIC_IRQ_INT2_CHGDETREUN` appears to mean CHGDETRUN. Existing consumers may depend on these names, but new code can easily search for the corrected spelling and miss them. The primary PMIC address space mixes LED, PMIC, and charger registers, so range assumptions are unsafe. Charger and battery state enums encode raw field values and must be masked/shifted before comparison.

## Test/Build Signals
Build signals include MAX77693 MFD, charger, MUIC, flash LED, haptic, regulator, and IRQ code compiling with these private constants. Runtime signals include correct source IRQ demultiplexing, MUIC ADC/charger-type detection, flash current/timeout programming, charger state decoding, Safeout control, and haptic register access on MAX77693 hardware.
