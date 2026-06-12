# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-is-i2c.h

## Purpose
This header declares the registration helpers for the FIMC-IS ISP I2C platform driver.

## Important APIs/data structures
It exposes `fimc_is_register_i2c_driver()` and `fimc_is_unregister_i2c_driver()`. No structs or constants are defined here.

## Control flow
There is no executable flow. Callers use the register helper during module initialization and the unregister helper during module exit or init failure rollback.

## Dependencies
The header intentionally has no includes, because it only declares two functions.

## Integration points
`fimc-is.c` includes this header and calls the helpers from `fimc_is_module_init()` and `fimc_is_module_exit()`.

## Risks
The declarations must stay synchronized with `fimc-is-i2c.c`. Any future split into a separately loadable module would need symbol exports or another registration strategy.

## Test/build signals
Successful build of `fimc-is.c` against the helper declarations and successful link of the composite `exynos-fimc-is` object are the relevant signals.
