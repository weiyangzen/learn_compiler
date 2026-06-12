# Research: sources/linux/drivers/input/misc/da9063_onkey.c

## Purpose
`da9063_onkey.c` reports ONKEY events for DA9063, DA9062, and DA9061-family Dialog PMICs. It supports short press reporting, long press polling until release, wake IRQ setup, and PMIC shutdown when the fault log indicates a key-reset condition.

## Important APIs/Data Structures
`struct da906x_chip_config` abstracts register addresses and masks that differ between DA9063 and DA9062-compatible chips. `struct da9063_onkey` stores delayed work, input device, device/regmap pointers, chip config, physical path string, and whether `KEY_POWER` long-press behavior is enabled.

The file relies on `regmap_read()`, `regmap_write()`, `regmap_update_bits()`, `devm_request_threaded_irq()`, `dev_pm_set_wake_irq()`, `device_property_read_bool()`, and devm delayed-work/input helpers.

## Control Flow
`da9063_onkey_probe()` matches chip config from OF data, obtains the parent regmap, reads `dlg,disable-key-power`, allocates an input device, initializes autocancel delayed work, requests the named `ONKEY` IRQ, configures it as a wake IRQ where possible, and registers input.

`da9063_onkey_irq_handler()` reads the ON status. If long-press reporting is enabled and the key is still asserted, it reports press and schedules `da9063_poll_on()` immediately. Otherwise, it emits a press/release pair as a short press. `da9063_poll_on()` polls the status register every 50 ms until release, clears key-delay lock on release, reports release, checks the fault log for key reset, clears it, and writes PMIC shutdown when needed.

## Dependencies
The file depends on DA9063 and DA9062 MFD register headers, a parent regmap, platform IRQ resources, OF matching, input core, workqueues, and wake IRQ PM helpers.

## Integration Points
OF compatibles `dlg,da9063-onkey` and `dlg,da9062-onkey` select the right config. The platform driver name is `DA9063_DRVNAME_ONKEY`; it uses an IRQ resource named `ONKEY` and an optional firmware property `dlg,disable-key-power`.

## Risks
Long-press release is polling-based and can repeat indefinitely if status reads fail. The handler treats a failed status read as a short press path, which may mask transient bus errors as input events. The shutdown path writes directly to the PMIC after KEY_RESET fault detection, so incorrect masks or stale fault logs can have severe power-management effects.

## Test/Build Signals
Build requires the DA906x MFD headers and regmap/input support. Runtime signals include successful wake IRQ setup or a warning if wake setup fails, short and long `KEY_POWER` events in evdev, and correct fault-log clearing/shutdown behavior on key-reset-capable hardware.
