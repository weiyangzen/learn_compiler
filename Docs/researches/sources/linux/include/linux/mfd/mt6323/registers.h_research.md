# Research: sources/linux/include/linux/mfd/mt6323/registers.h

## Purpose
This header defines the MT6323 PMIC register address map. It provides compile-time register offsets for charger, startup, speaker, top-level clock/reset/status, interrupt, regulator, RTC, audio, AUXADC, and accessory-detection blocks.

## Important APIs/Data Structures
There are no functions or structs. The important contract is the `MT6323_*` macro namespace, including sequential `MT6323_CHR_CON*`, `MT6323_STRUP_CON*`, `MT6323_SPK_CON*`, chip ID and top-control registers, set/clear variants for top clocks/resets/interrupts, regulator control/status registers, RTC registers, `MT6323_AUDTOP_CON*`, `MT6323_AUXADC_ADC*` and `MT6323_AUXADC_CON*`, and `MT6323_ACCDET_CON*`.

## Control Flow
Runtime drivers use these constants as regmap offsets. Common flow is read chip/top status, configure interrupts through INT registers, control regulators or charger through block-specific `*_CON*` registers, and read AUXADC or accessory-detect result registers as needed.

## Dependencies
The file has no includes. It depends on the MediaTek PMIC regmap implementation interpreting these offsets with the correct register width and stride.

## Integration Points
The register map integrates with `mt6323/core.h` IRQ numbers, regulator drivers, charger/power drivers, RTC, audio, AUXADC, and accessory detection. Set/clear register pairs are intended for atomic bit operations through the PMIC bus.

## Risks
Register offsets are raw hardware ABI and must match the PMIC datasheet. Many registers are sequential and similarly named, making off-by-one mistakes likely when adding users. Drivers must use set/clear registers where required instead of read-modify-writeing latch-sensitive controls.

## Test/Build Signals
Build signals are successful compilation of MT6323 child drivers using the macros. Runtime signals include readable chip ID/status registers, working interrupt enable/status mapping, regulator and charger writes taking effect, RTC access succeeding, and AUXADC/accessory-detect data appearing at the declared offsets.
