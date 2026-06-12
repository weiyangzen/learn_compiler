# Research: sources/linux/drivers/phy/phy-core.c

## Purpose
This file is the generic Linux PHY framework implementation. It creates the `phy` class, registers PHY devices/providers, resolves PHY consumers through device tree or lookup tables, wraps runtime PM and regulators, and dispatches standard operations such as init, power, configure, validate, reset, and notifications.

## Important APIs/Data Structures
Global state includes `phy_provider_list`, lookup list `phys`, `phy_provider_mutex`, `phy_ida`, and `phy_debugfs_root`. Major exported consumer APIs include `phy_get()`, `devm_phy_get()`, optional variants, `of_phy_get()`, `phy_put()`, `phy_init()`, `phy_power_on()`, `phy_power_off()`, `phy_exit()`, `phy_set_mode_ext()`, `phy_configure()`, and `phy_validate()`. Provider APIs include `phy_create()`, `devm_phy_create()`, `phy_destroy()`, `__of_phy_provider_register()`, `__devm_of_phy_provider_register()`, and provider unregister helpers.

## Control Flow
Provider drivers create `struct phy` devices, attach `struct phy_ops`, and register an OF provider with an xlate callback. Consumers call `phy_get()` or OF/devm variants, which parse phandles or lookup table entries, get module/device references, and add a stateless device link. Runtime operations take the PHY mutex, guard first/last transitions with `init_count` and `power_count`, run optional callbacks, and pair runtime-PM and regulator state. Device-managed wrappers allocate devres objects that call the matching put/destroy/unregister function on detach.

## Dependencies
The implementation depends on the device model, OF, module references, debugfs, IDA, regulator consumers, runtime PM, mutexes, and `linux/phy/phy.h`. It is initialized with `device_initcall()` and cleaned by module exit.

## Integration Points
All generic PHY providers in this subset register with this framework, commonly using `devm_phy_create()` and `devm_of_phy_provider_register()`. Consumers use this file indirectly through public headers, including optional PHY handling for companion repeaters.

## Risks
Reference balance is central: module refs, device refs, devres, runtime PM, and regulators must remain paired. `phy_power_off()` and `phy_exit()` decrement counts without an explicit underflow guard, so callers must obey init/power sequencing. Provider lookup returns `-EPROBE_DEFER` for missing providers, which can mask real binding errors until providers appear.

## Test/Build Signals
Build signal is successful core framework compilation and symbol exports. Runtime signals include `/sys/class/phy` devices, debugfs `phy` entries, correct deferred probing, and balanced init/power transitions in provider drivers.
