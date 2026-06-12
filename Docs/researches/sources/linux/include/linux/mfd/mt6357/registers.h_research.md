# Research: sources/linux/include/linux/mfd/mt6357/registers.h

## Purpose

This header is the MT6357 PMIC register-address contract. It gives Linux MFD child drivers a single symbolic map for the chip's register space, covering identification, power status, GPIO, clocks, reset, interrupt, SPI wrapper, RTC, keys, charger, fuel gauge, AUXADC, buck regulators, LDO regulators, audio, and other PMIC functional blocks. It contains no executable logic; its value is keeping register offsets stable and named for code that uses regmap accessors.

## Important APIs/Data Structures

The file defines `MT6357_*` preprocessor constants only. Important groups include chip and top-level status registers such as `MT6357_HWCID`, `MT6357_SWCID`, `MT6357_TOPSTATUS`, `MT6357_PONSTS`, and `MT6357_POFFSTS`; GPIO registers with direct/set/clear variants such as `MT6357_GPIO_DIR0`, `MT6357_GPIO_DOUT0_SET`, and `MT6357_GPIO_MODE*`; interrupt registers such as `MT6357_MISC_TOP_INT_*`, `MT6357_TOP_INT_*`, and block-local `*_TOP_INT_*` constants; RTC registers under `MT6357_RTC_*`; battery/charger/AUXADC registers under `MT6357_CHR*`, `MT6357_FG*`, and `MT6357_AUXADC_*`; and regulator registers under `MT6357_BUCK_*` and `MT6357_LDO_*`.

There are no structs, enums, inline helpers, or function declarations. The naming convention is the API: consumers combine the address macros with regmap read, write, and update-bits calls.

## Control Flow

There is no runtime control flow in this header. Control is implied by hardware register sequencing in consumers: read chip/status registers, configure GPIO or clock/reset control, enable or mask interrupts, service status registers, and program regulator or ADC registers. The presence of `_SET` and `_CLR` address aliases signals that some fields are controlled through write-one set/clear register pairs rather than read-modify-write on the base register.

## Dependencies

The header is self-contained and includes no other headers. It depends only on the C preprocessor and kernel include guards. Functional users depend on the MediaTek PMIC MFD core, regmap, IRQ, regulator, RTC, charger, and ADC drivers to interpret the offsets and bitfields.

## Integration Points

This register map integrates with the broader MediaTek PMIC stack through `mt6397/core.h`, whose `enum chip_id` includes `MT6357_CHIP_ID`. MFD core code can instantiate child devices for regulators, RTC, keys, charger, AUXADC, and related blocks, while those children use these constants to address the shared PMIC regmap. The `*_TOP_INT_*` and block interrupt status constants are integration points for PMIC IRQ domain setup and interrupt dispatch.

## Risks

The main risk is address drift: a wrong numeric offset can silently program the wrong PMIC function. Because the file is mostly generated-looking register data, mechanical edits can also break naming consistency or duplicate an alias unintentionally. Consumers must respect the chip-specific MT6357 map rather than assuming compatibility with MT6358, MT6359, or MT6397. Registers with `_SET` and `_CLR` semantics also require correct write style; treating them as ordinary storage registers can cause missed or unintended bit changes.

## Test/Build Signals

Build coverage comes from compiling MediaTek PMIC consumers that include this header. Useful signals include successful MFD/regulator/RTC/IRQ driver builds, no undefined `MT6357_*` symbols, and no duplicate macro warnings. Runtime validation would be hardware-facing: chip ID reads match expected values, child drivers can probe through regmap, interrupts can be masked and acknowledged, and regulator/RTC/AUXADC operations touch the expected block registers.
