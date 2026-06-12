# Research: sources/linux/include/linux/mfd/mt6328/registers.h

## Purpose
This header defines the MT6328 PMIC register address map. It is a large macro-only contract for startup, identity, top-level control, interrupts, regulators, RTC, audio, AUXADC, accessory detection, charger, battery-on, oscillator calibration, and VRTC PWM registers.

## Important APIs/Data Structures
The significant interfaces are `MT6328_*` register macros. Major families include `MT6328_STRUP_CON*`, `MT6328_HWCID`/`SWCID`, top status/control and set/clear clock/reset registers, interrupt enable/status controls, regulator and over-current status registers, RTC and RTC spare registers, audio top controls, AUXADC data/request/control/debug registers, `MT6328_ACCDET_CON*`, `MT6328_CHR_CON*`, `MT6328_BATON_CON0`, `MT6328_EOSC_CALI_CON*`, and `MT6328_VRTC_PWM_CON0`.

## Control Flow
Drivers use the macros as regmap offsets. The typical flow is identity/status detection, top-level clock/reset/interrupt setup, regulator/charger programming, RTC operations, AUXADC request and result reads, and accessory-detection state-machine configuration through `ACCDET` registers.

## Dependencies
The file has no includes. Consumers depend on the PMIC regmap bus using the same address width and on `mt6328/core.h` for IRQ numbering.

## Integration Points
Integration spans MT6328 MFD core, IRQ controller, regulators, RTC, charger/power-supply, AUXADC, audio, and accessory-detection child drivers. Set/clear variants integrate with code paths that need atomic bit updates on top-level registers.

## Risks
The map contains more than 800 lines of similarly named macros, so copy/paste and address-range errors are high risk. Because these are raw addresses, any change affects hardware access directly. IRQ code must align status/control offsets with the enum grouping in `mt6328/core.h`.

## Test/Build Signals
Build signals are successful compilation of MT6328 drivers referencing the macro names. Runtime signals include readable HWCID/SWCID registers, working IRQ enable/status handling, regulator and charger behavior at expected registers, RTC alarms, AUXADC conversions, and accessory-detect interrupts.
