# Research: sources/linux/drivers/power/reset/st-poweroff.c

## Purpose
Provides STMicroelectronics STi restart support through syscon/regmap reset registers.

## Important APIs/Data Structures
`struct reset_syscfg` describes the syscfg offset, mask, and reset value. Key objects are `stih407_reset`, global `st_restart_syscfg`, `st_restart`, `st_restart_nb`, OF match table, and `st_reset_probe`.

## Control Flow
Probe matches SoC reset configuration, obtains the syscon regmap, stores the reset config, and registers a restart notifier. The notifier writes the configured reset bits through regmap.

## Dependencies
Depends on `ARCH_STI`, OF/device matching, syscon/regmap, platform devices, and restart notifiers.

## Integration Points
Selected by `POWER_RESET_ST`; it integrates STi SoC reset registers into the generic restart path as a built-in driver.

## Risks
Global state allows only one active reset syscfg. Incorrect mask/value data can alter unrelated syscfg bits. Restart notifier priority must coexist with other restart providers.

## Test/Build Signals
Build under `ARCH_STI`. Runtime tests should probe supported compatibles and verify syscon update during reboot.
