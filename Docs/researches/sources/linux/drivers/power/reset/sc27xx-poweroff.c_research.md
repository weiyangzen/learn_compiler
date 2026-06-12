# Research: sources/linux/drivers/power/reset/sc27xx-poweroff.c

## Purpose
Implements Spreadtrum/Unisoc SC27xx PMIC poweroff support with syscore shutdown handling.

## Important APIs/Data Structures
Important functions are `sc27xx_poweroff_shutdown`, `sc27xx_poweroff_do_poweroff`, `sc27xx_poweroff_probe`, and the `sc27xx_poweroff_driver`. It uses syscore ops and PMIC regmap state.

## Control Flow
Probe obtains the PMIC regmap and records the poweroff control data. The shutdown/syscore path prepares PMIC state for poweroff, and `sc27xx_poweroff_do_poweroff` writes the final PMIC register sequence.

## Dependencies
Depends on `MFD_SC27XX_PMIC` or compile-test, regmap, syscore ops, CPU/PM helpers, and platform devices.

## Integration Points
Selected by `POWER_RESET_SC27XX`; it integrates the SC27xx PMIC into Linux poweroff sequencing.

## Risks
Syscore operations run late and must avoid dependencies that may already be suspended. Register writes must match PMIC generation. Global poweroff state can conflict if multiple PMIC instances exist.

## Test/Build Signals
Build with SC27xx PMIC support. Runtime tests should verify probe, syscore shutdown callback execution, PMIC register writes, and module unload cleanup if built as a module.
