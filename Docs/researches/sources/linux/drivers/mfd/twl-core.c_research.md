# Research: sources/linux/drivers/mfd/twl-core.c

## Purpose
This is the core driver for TWL4030/TWL5030/TWL6030/TWL6032/TPS659x0 companion PMIC/audio chips. It creates multiple I2C slave clients, exports module-relative register access helpers, initializes clocks and IRQ support, handles selected power-off behavior, and populates child devices from OF.

## Important APIs/Data Structures
`struct twl_private` holds global readiness, ID code, class ID, module map, and per-slave clients/regmaps. `twl4030_map[]` and `twl6030_map[]` translate logical module IDs to slave IDs and base offsets. Exported APIs include `twl_rev()`, `twl_i2c_write()`, `twl_i2c_read()`, `twl_set_regcache_bypass()`, `twl_get_type()`, `twl_get_version()`, and `twl_get_hfclk_rate()`.

## Control Flow
`twl_probe()` requires an OF node and a single global instance. It creates a `twl` platform device, selects class-specific maps/regmap configs, creates dummy I2C clients for additional slave addresses, initializes regmaps, marks the core ready, configures clocks, reads IDCODE for TWL4030-class chips, initializes class-specific IRQ support, applies TWL4030 pull-up/SmartReflex setup, adds TWL6030/TWL6032 clock children when needed, installs TWL6030 power-off if requested, and runs `of_platform_populate()`. Remove exits IRQ support and unregisters dummy clients.

## Dependencies
Dependencies include I2C, regmap, MFD core, OF platform population, clocks, regulator machine definitions, IRQ helpers, and local `twl-core.h` IRQ prototypes.

## Integration Points
All TWL child drivers rely on exported module-relative `twl_i2c_*` helpers and the global `twl_priv`. `twl4030-irq.c` and TWL6030 IRQ code are initialized from this file. OF child nodes bind below the core, with auxdata mapping for `twl4030-gpio`.

## Risks
Only one TWL instance is supported. Register access before `ready` fails with `-EPERM`. Module-map order must stay synchronized with public `TWL*_MODULE_*` definitions. A separate platform device named `twl` is allocated and only unregistered on probe failure in this source path. Global `pm_power_off` ownership is legacy.

## Test/Build Signals
Signals include dummy I2C client creation for all slaves, regmap initialization, IDCODE read for TWL4030, IRQ base creation, OF child population, TWL6030 clock child creation, and suspend/resume disabling/enabling the parent IRQ.
