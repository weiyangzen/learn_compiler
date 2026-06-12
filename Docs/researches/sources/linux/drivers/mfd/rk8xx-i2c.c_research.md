# Research: sources/linux/drivers/mfd/rk8xx-i2c.c

## Purpose

This file is the I2C transport frontend for Rockchip RK8xx PMICs. It selects a variant-specific regmap configuration and cache volatility policy from DT match data, initializes the I2C regmap, and delegates common PMIC setup to `rk8xx_probe()`.

## Important APIs/Data Structures

- `struct rk8xx_i2c_platform_data` pairs a regmap configuration with an RK8xx variant ID.
- Volatile-register callbacks `rk801_is_volatile_reg()`, `rk806_is_volatile_reg()`, `rk808_is_volatile_reg()`, `rk816_is_volatile_reg()`, and `rk817_is_volatile_reg()` define per-variant cache behavior.
- Regmap configs cover RK801/RK805/RK806/RK808/RK816/RK817/RK818, with RK809 sharing RK817 config.
- `rk8xx_i2c_of_match[]` maps `rockchip,rk*` compatibles to platform data.
- I2C PM and shutdown hooks delegate to shared core APIs.

## Control Flow

- `rk8xx_i2c_probe()` obtains match data, initializes an I2C regmap using the selected config, and calls `rk8xx_probe()` with variant ID, client IRQ, and regmap.
- `rk8xx_i2c_shutdown()` calls `rk8xx_shutdown()` for final pin/function adjustment on shutdown.
- `rk8xx_i2c_pm_ops` calls `rk8xx_suspend()` and `rk8xx_resume()` during system sleep transitions.
- Module registration uses `module_i2c_driver()`.

## Dependencies

- Depends on I2C, regmap, OF matching, PM ops, and the shared RK8xx core/header from `<linux/mfd/rk808.h>`.
- Requires `rk8xx-core.c` to provide exported common probe, shutdown, suspend, and resume APIs.
- DT must provide a compatible that maps to a supported variant.

## Integration Points

- This frontend is the normal path for RK801/RK805/RK806/RK808/RK809/RK816/RK817/RK818 over I2C.
- The selected regmap cache policy controls what the shared core and child drivers see as cached versus live hardware.
- The I2C client IRQ is passed directly to the shared core, which requires a nonzero IRQ.
- Shutdown and PM callbacks keep transport registration thin while centralizing PMIC-specific behavior in the core.

## Risks

- Incorrect volatile-register classification can produce stale time, interrupt, charger, or gas-gauge state.
- RK817 uses `REGCACHE_NONE`, unlike most other variants, so behavior differs significantly across variants.
- Missing match data returns `-ENODEV`; non-DT I2C ID matching is not defined in this file.
- Because the core requires an IRQ, an otherwise accessible I2C regmap will still fail without client IRQ wiring.

## Test/Build Signals

- Build signal: links against exported `rk8xx_probe`, `rk8xx_shutdown`, `rk8xx_suspend`, and `rk8xx_resume`.
- Probe signal: regmap initialization errors are reported through `dev_err_probe()`.
- DT signal: each supported compatible should select the intended variant and regmap max register.
- PM signal: suspend/resume and shutdown should call through to the shared core without transport-specific register writes here.
