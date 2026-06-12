# Research: sources/linux/include/linux/mfd/max77843-private.h

## Purpose
This private MAX77843 header defines the hardware contract shared by MAX77843 MFD child drivers. It names the chip's I2C sub-addresses, register offsets, interrupt numbers, bit masks, switch settings, and charger current limits for topsys, haptic, LED, charger, fuel-gauge, and MUIC blocks.

## Important APIs/Data Structures
There are no callable functions or C structs in this header. The important interfaces are enum and macro contracts: `I2C_ADDR_TOPSYS`, `I2C_ADDR_CHG`, `I2C_ADDR_FG`, and `I2C_ADDR_MUIC`; register enums such as `enum max77843_sys_reg`, `enum max77843_charger_reg`, `enum max77843_muic_reg`, and `enum max77843_fuelgauge`; interrupt enums `enum max77843_irq` and `enum max77843_irq_muic`; and bitfield macros for MAINCTRL1, MCONFIG, CHG_CNFG, CHG_INT, MUIC STATUS/CONTROL, and SAFEOUTCTRL.

## Control Flow
The file contributes compile-time constants only. Runtime flow is expected to be: the MAX77843 core instantiates I2C/regmap access for each sub-address, IRQ code maps `MAX77843_*IRQ*` enum values to register bits, and child drivers use masks such as `MAX77843_MUIC_CONTROL1_SW_USB` or `MAX77843_CHG_FAST_CHG_CURRENT_*` to update device registers.

## Dependencies
The header includes `<linux/i2c.h>` and `<linux/regmap.h>` because users operate through I2C clients and regmap-backed register access. It also relies on common kernel bit helpers such as `BIT()`.

## Integration Points
Integration points include charger/power-supply code using charger current and status masks, extcon or MUIC code using cable-detection status and switch path macros, LED and haptic drivers using register enums, regulator code using SAFEOUT control masks, and interrupt code using the shared IRQ numbering.

## Risks
Register and bitfield values are hardware ABI: a wrong offset or mask can drive charger, MUIC, safeout, or haptic hardware incorrectly. The file also separates PMIC and MUIC IRQ spaces; mixing `MAX77843_IRQ_NUM` with `MAX77843_MUIC_IRQ_NUM` would break IRQ mapping. Current limits are expressed in microamps and must be converted consistently by child drivers.

## Test/Build Signals
Build signal is compile success of MAX77843 MFD and child drivers that include this private header. Useful runtime signals are successful regmap reads from the listed sub-addresses, correct IRQ registration count, charger current programming within declared min/max/step, and MUIC cable events matching the status masks.
