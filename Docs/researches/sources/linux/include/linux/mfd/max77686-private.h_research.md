# Research: sources/linux/include/linux/mfd/max77686-private.h

## Purpose
This private header defines the internal register, IRQ, chip-type, and state contract for Maxim MAX77686 and MAX77802 PMIC MFD support. It covers PMIC and RTC register maps for both chips, interrupt group and IRQ IDs, mask bits, and the shared `struct max77686_dev`.

## Important APIs/Data Structures
`MAX77686_REG_INVALID` marks invalid register slots. `enum max77686_pmic_reg` and `enum max77686_rtc_reg` map MAX77686 PMIC and RTC registers. `enum max77802_pmic_reg` and `enum max77802_rtc_reg` map the related MAX77802 PMIC and RTC register spaces, including additional buck/LDO and RTC offsets.

`enum max77686_irq_source` names PMIC_INT1, PMIC_INT2, and RTC_INT groups. `enum max77686_irq` defines power-on, JIG, ACOK, ONKEY, MRSTB, thermal, and RTC alarm/periodic/reset IRQ IDs. Mask macros define the corresponding INT1, INT2, and RTCINT bits. `struct max77686_dev` stores device and I2C client pointers, chip type, regmap, IRQ chip data, parent IRQ, IRQ lock, and current/cache mask arrays. `enum max77686_types` distinguishes MAX77686 and MAX77802.

## Control Flow
The MFD core detects the chip type, selects the correct PMIC/RTC register map, initializes regmap and IRQ mask cache state, and registers regulator and RTC children. IRQ handling reads grouped interrupt status, applies masks, and dispatches per-event IRQs. RTC and regulator children use the chip-specific register enums to access time/alarm and power-control registers.

## Dependencies
The header depends on Linux I2C, regmap, module, mutex, device, and bit helpers. It is internal to the MAX77686/MAX77802 MFD and child drivers.

## Integration Points
Integration points include PMIC regulator control, RTC time/alarm handling, power button and cable/JIG events, thermal alarms, regmap IRQ handling, and chip-type-specific MAX77802 regulator expansion.

## Risks
MAX77686 and MAX77802 RTC register ranges differ significantly; using the wrong enum for the selected type can target invalid registers. `enum max77686_irq` reuses zero for RTC IRQ IDs after PMIC IDs, so code must pair IRQ IDs with their group rather than treat the enum as globally dense. IRQ mask cache arrays are indexed by `MAX77686_IRQ_GROUP_NR` and must stay synchronized with group definitions. Private register names should not leak into unrelated drivers.

## Test/Build Signals
Build signals include MFD, regulator, RTC, and IRQ code compiling against both chip maps. Runtime signals include correct chip-type selection, regulator register access to expected MAX77686 or MAX77802 offsets, RTC time/alarm reads and writes, mask cache synchronization, and delivery of power, thermal, and RTC IRQs.
