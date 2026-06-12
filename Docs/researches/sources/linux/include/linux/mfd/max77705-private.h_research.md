# Research: sources/linux/include/linux/mfd/max77705-private.h

## Purpose
This private header defines Maxim MAX77705 register and bitfield constants for PMIC, charger, fuel gauge, RGB LED, haptics, interrupt source routing, hardware revision, and charger state interpretation. It is intended for internal MAX77705 family children, building on the shared MAX77693-family MFD model.

## Important APIs/Data Structures
Source IRQ macros route charger, TOP, fuel-gauge, and USB-C interrupts. PMIC masks define revision/version extraction, main control bias enable, haptic configuration bits, system interrupt bits, RGB LED enable width, and RGB blink delay conversion ranges.

`enum max77705_hw_rev` names hardware passes. `enum max77705_reg` maps PMIC registers. `enum max77705_chg_reg` defines charger register offsets relative to base `0xB0`. `enum max77705_fuelgauge_reg` maps fuel-gauge measurement, capacity, alert, configuration, and voltage/current registers. `enum max77705_led_reg` maps RGB LED registers relative to base `0x30`. Charger enums define battery state and charge type values.

## Control Flow
The MFD core and children read PMIC revision, route source interrupts, and use block-specific register maps for charger, fuel-gauge, haptic, and RGB LED operations. Charger code interprets details fields into battery/charge enums. LED code converts requested blink delays into the stepped ranges defined by the RGB delay macros.

## Dependencies
The header uses Linux `BIT()` and `GENMASK()` helpers through including context. Consumers depend on regmap access and the common MAX77693-family state structure for the actual device/regmap handles.

## Integration Points
Integration points include TOP/system interrupt handling, charger/power-supply, fuel-gauge battery reporting, RGB LED control, haptic control, PMIC revision detection, and USB-C interrupt routing.

## Risks
Charger and LED enums are offset-based rather than absolute for some blocks, so consumers must add the documented base where appropriate. RGB blink delay ranges are piecewise; incorrect conversion can select the wrong hardware interval. Fuel-gauge register names are generic enough to collide if included carelessly, so internal use should keep namespace scope clear. Hardware pass differences may require branching on `enum max77705_hw_rev`.

## Test/Build Signals
Build signals include MAX77705 PMIC, charger, fuel-gauge, RGB LED, haptic, and IRQ code compiling with these constants. Runtime signals include correct PMIC revision decoding, source IRQ routing, charger state reporting, fuel-gauge readings from expected registers, RGB LED brightness/blink operation, and haptic enable/mode control.
