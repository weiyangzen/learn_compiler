# Research: sources/linux/include/linux/mfd/mt6332/registers.h

## Purpose
This header defines the MT6332 PMIC register map. It covers identity, DDR reference, test, top-level control/status, flash, core/status, charger, boost, clocks/resets, interrupts, regulators, RTC, AUXADC, fuel-gauge ADC, OTP, LDO, WLED, speaker, and debug/test register ranges.

## Important APIs/Data Structures
The file exposes only `MT6332_*` macros. Important families include `MT6332_HWCID`/`SWCID`, `MT6332_DDR_VREF_*`, `MT6332_FLASH_CON*`, `MT6332_CORE_CON*`, `MT6332_STA_CON*`, `MT6332_CHR_CON*`, `MT6332_BOOST_CON*`, top clock/reset and interrupt set/clear/status registers, regulator controls, RTC registers, AUXADC data/control registers, `MT6332_FGADC_CON*`, OTP value registers, `MT6332_LDO_CON*`, `MT6332_IWLED_*`, `MT6332_SPK_CON*`, and debug/test mux registers.

## Control Flow
Drivers use these macros as regmap offsets during chip identification, interrupt setup, flash/charger/boost configuration, regulator control, RTC operations, AUXADC and fuel-gauge ADC reads, OTP access, WLED control, speaker control, and debug/test handling.

## Dependencies
There are no includes. Consumers depend on the MT6332 PMIC regmap bus configuration and the IRQ numbering from `mt6332/core.h`.

## Integration Points
The map integrates with MT6332 MFD core, IRQ controller, regulator, charger, flash/WLED, RTC, AUXADC/fuel-gauge, speaker, OTP, and debug-oriented drivers. The interrupt register offsets must align with the four interrupt groups declared in the core header.

## Risks
The register map starts at high offsets around `0x8000`, so consumers must use the correct bus addressing mode. The file is large and contains many sequential register families; wrong offsets can affect power, charger, or flash hardware. OTP and test/debug registers need conservative access because they may be one-time or diagnostic state.

## Test/Build Signals
Build signals include successful compilation of MT6332 drivers referencing these macros. Runtime signals include readable HWCID/SWCID, correct interrupt group operation, successful charger/boost/flash setup, regulator and RTC behavior, AUXADC/fuel-gauge readings, and WLED/speaker controls responding at declared offsets.
