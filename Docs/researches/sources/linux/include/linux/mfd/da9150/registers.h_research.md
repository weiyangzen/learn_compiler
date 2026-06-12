# Research: sources/linux/include/linux/mfd/da9150/registers.h

## Purpose
This header provides the DA9150 PMIC/charger register map and bit definitions. It gives child drivers stable names for status, event, IRQ mask, GPIO, adapter detection, charger, fuel-gauge, GPADC, coulomb counter, auxiliary temperature, and firmware/core-control registers.

## Important APIs/Data Structures
The file exports macros only. Register addresses are 16-bit and include page-control anchors such as `DA9150_PAGE_CON_*`. Bit fields consistently use `*_SHIFT` and `*_MASK`, with named values for charger states, VBUS/OTG modes, GPADC result packing, core bootloader state, firmware download controls, and temperature/battery controls.

## Control Flow
There is no direct control flow. Consumer drivers perform a sequence of regmap operations: select or encode a page, read status/event registers, mask or clear interrupts, configure charger/VBUS/OTG fields, trigger ADC conversions, and collect multi-register results.

## Dependencies
The header includes `<linux/bitops.h>` for `BIT()`. It is paired with `da9150/core.h`, whose register access helpers use these symbolic addresses.

## Integration Points
Power-supply, charger, fuel-gauge, ADC, GPIO, and interrupt code all share this register vocabulary. `DA9150_EVENT_*` and `DA9150_IRQ_MASK_*` constants integrate with the parent regmap-irq setup.

## Risks
The file repeats generic page field names in multiple sections, so include order is safe but readers can confuse repeated definitions with separate registers. Multi-byte ADC and coulomb-counter results require correct high/low masking. Incorrect charger or VBUS masks can affect power-path safety.

## Test/Build Signals
Build signals are child drivers compiling with the macros and no duplicate-definition warnings beyond intentional identical macros. Runtime signals include correct charger state decoding, IRQ masking, ADC conversion results, and successful access to registers above page zero.
