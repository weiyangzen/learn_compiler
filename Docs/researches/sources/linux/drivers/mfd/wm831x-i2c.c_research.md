# Research: sources/linux/drivers/mfd/wm831x-i2c.c

## Purpose
This file is the I2C bus front end for WM831x/WM832x PMICs. It binds I2C device IDs or OF compatibles to a WM831x variant, creates the I2C regmap, copies optional platform data, and delegates common chip initialization to the WM831x core.

## Important APIs/data structures
The main entry point is `wm831x_i2c_probe()`. `wm831x_i2c_id[]` maps `"wm8310"`, `"wm8311"`, `"wm8312"`, `"wm8320"`, `"wm8321"`, `"wm8325"`, and `"wm8326"` names to `enum wm831x_parent` values. `wm831x_pm_ops` hooks suspend and poweroff to core helpers. `wm831x_i2c_driver` registers the driver name `"wm831x"`, OF match table `wm831x_of_match`, and the probe/id table. `wm831x_i2c_init()` registers the driver at `subsys_initcall` time.

## Control flow
Probe gets match data, rejects unmatched devices, allocates `struct wm831x` with devres, stores it as I2C client data, records `dev` and variant type, initializes `wm831x->regmap` with `devm_regmap_init_i2c()` and the exported `wm831x_regmap_config`, copies platform data if present, then calls `wm831x_device_init(wm831x, i2c->irq)`. Suspend retrieves driver data and calls `wm831x_device_suspend()`. Poweroff retrieves driver data, calls `wm831x_device_shutdown()`, and returns success.

## Dependencies
The file depends on Linux I2C, OF matching, regmap, devres allocation, MFD core headers, and WM831x platform data. It depends on `wm831x_regmap_config`, `wm831x_of_match`, and core init/suspend/shutdown functions from `wm831x-core.c`.

## Integration points
The I2C wrapper is selected by board files, I2C device tables, or device tree compatible strings. It supplies the IRQ line from `struct i2c_client` to the common IRQ code and passes platform initialization hooks through `wm831x->pdata`. Child devices are not created here; they are created by the core after bus setup succeeds.

## Risks
If match data is absent or inconsistent, probe fails before any register access. Platform data is copied by value, so pointer members inside the platform data must remain valid according to their own lifetime rules. The driver does not define a remove path, relying on devres and the suppress-bind-attrs policy for non-hotplug system PMIC usage. Any error in `wm831x_regmap_config` affects all I2C register I/O.

## Test/build signals
Build coverage requires I2C and WM831x core support. Runtime signals are successful `i2c_add_driver()` during subsystem init, no regmap allocation error, correct variant match from ID or OF data, and successful completion of `wm831x_device_init()`. Suspend and poweroff paths can be checked through system PM callbacks on boards using an I2C-connected WM831x.
