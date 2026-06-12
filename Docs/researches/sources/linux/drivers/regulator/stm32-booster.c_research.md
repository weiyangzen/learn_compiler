# Research: sources/linux/drivers/regulator/stm32-booster.c

## Purpose
This file implements STM32 booster regulator support for STM32H7 and STM32MP1 system configuration blocks. It exposes a fixed 3.3 V `booster` regulator controlled through SYSCFG registers.

## Important APIs and Data Structures
Two regulator descriptors are provided: `stm32h7_booster_desc` uses direct regmap enable/disable helpers on `STM32H7_SYSCFG_PMCR`, while `stm32mp1_booster_desc` uses custom set/clear register writes through `stm32mp1_booster_enable()` and `stm32mp1_booster_disable()`. The ops tables only expose enable, disable, and status because the voltage is fixed.

## Control Flow
`stm32_booster_probe()` gets the SYSCFG regmap via the `st,syscfg` phandle, selects the descriptor from OF match data, fills regulator config with regmap, OF node, and init data, then registers the fixed regulator. For STM32MP1, enable writes the booster bit to `PMCSETR` and disable writes it to `PMCCLRR`; status reads the set register through generic regmap status handling.

## Dependencies
The driver depends on platform devices, OF matching, syscon regmap lookup, and the regulator framework. Supported compatibles are `st,stm32h7-booster` and `st,stm32mp1-booster`.

## Integration Points
Device tree supplies the booster node and `st,syscfg` phandle. Consumers request the `booster` regulator, which is supplied by `vdda`. The driver integrates with the SoC SYSCFG block rather than a separate PMIC.

## Risks
STM32MP1 status depends on reading `PMCSETR`, so the syscon regmap must reflect current state in that register. The driver does not validate missing match data beyond passing it into regulator init data lookup. There is no voltage selection or fault reporting because this is a fixed internal regulator.

## Test and Build Signals
Build signals include syscon, regmap, platform, OF, and regulator support. Runtime validation should check `st,syscfg` phandle resolution, descriptor selection by compatible string, enable and disable register writes for both SoC variants, fixed 3.3 V reporting, and proper application of regulator constraints.
