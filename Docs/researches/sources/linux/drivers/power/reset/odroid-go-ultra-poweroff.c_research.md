# Research: sources/linux/drivers/power/reset/odroid-go-ultra-poweroff.c

## Purpose
Implements Odroid Go Ultra poweroff preparation by coordinating with PMIC I2C devices before registering a system poweroff handler.

## Important APIs/Data Structures
`struct odroid_go_ultra_poweroff_data` stores PMIC device references and state. Important functions include `odroid_go_ultra_poweroff_prepare`, PMIC-device get/put helpers, probe, init, and exit functions.

## Control Flow
Module init registers a platform driver/device arrangement for the board-specific poweroff path. Probe locates required PMIC I2C devices by compatible string, stores references with cleanup actions, and registers a managed poweroff prepare/handler. The callback writes PMIC settings needed before final shutdown.

## Dependencies
Depends on Meson or compile-test, built-in I2C and OF, platform devices, sys-off handlers, and PMIC devices identified through device-tree.

## Integration Points
Selected by `POWER_RESET_ODROID_GO_ULTRA_POWEROFF`; it is a board-specific integration layer between Odroid hardware design and PMIC shutdown behavior.

## Risks
The Kconfig requires `I2C=y`, reflecting that late poweroff cannot depend on unloadable I2C support. Device lookup by compatible must match board DT exactly. PMIC reference handling must avoid dangling device pointers during remove.

## Test/Build Signals
Build with `ARCH_MESON` or compile-test and built-in I2C. Tests should verify PMIC discovery, devm cleanup, poweroff callback register writes, and module init/exit behavior.
