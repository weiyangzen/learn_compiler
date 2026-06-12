# Research: sources/linux/drivers/regulator/devres.c

## Purpose

`devres.c` implements resource-managed regulator framework helpers. It wraps regulator get/put, bulk get/free, enable/disable, registration, supply aliases, notifier registration, IRQ helpers, and OF regulator lookup so resources are automatically unwound when a device is detached.

## Important APIs and Data Structures

- `_devm_regulator_get()` is the common managed get helper for normal, exclusive, and optional lookup.
- `devm_regulator_get*()` and `devm_regulator_get_enable*()` are consumer-facing managed regulator acquisition helpers.
- `devm_regulator_get_enable_read_voltage()` gets an optional regulator, enables it, installs cleanup, reads its voltage, and returns the microvolt value.
- `struct regulator_bulk_devres` tracks a bulk consumer array and count.
- `_devm_regulator_bulk_get()` backs normal and exclusive bulk-get APIs.
- `devm_regulator_bulk_get_const()` copies static const bulk data into devm memory.
- `devm_regulator_bulk_get_enable()` gets supplies by name and enables all with unwind handling.
- `devm_regulator_register()` wraps provider-side `regulator_register()`.
- Supply alias and notifier match structs support managed unregister/release.
- `devm_regulator_irq_helper()` wraps regulator IRQ helper lifetime with a devm action.
- `_devm_of_regulator_get()` backs OF-node-specific managed lookups when OF is enabled.

## Control Flow

Managed get helpers allocate a devres object, call the underlying regulator core function, and either add a release action or free the devres allocation on error. Managed put functions locate the matching devres object and release it early.

Get-and-enable helpers first acquire the regulator, enable it, and install a devm action to disable it. If enabling or action registration fails, they release the regulator. The voltage-read helper additionally removes the disable action and puts the regulator when `regulator_get_voltage()` fails.

Bulk get stores the caller's consumer array in a devres object and calls the underlying bulk getter. Bulk get-enable allocates a managed consumer array, enables supplies sequentially, installs a bulk disable action, and unwinds already-enabled regulators plus managed bulk put on failure.

Provider-side managed registration stores the returned `regulator_dev` in a devres object and unregisters it on device detach. Alias and notifier helpers register the resource first, then add matching devres state so early unregister can find the correct object.

## Dependencies

- Regulator consumer and driver core internals from public headers and `internal.h`.
- Linux devres APIs, module exports, regmap include availability, and OF support for the conditional OF helpers.
- Underlying regulator core functions such as `_regulator_get()`, `_regulator_bulk_get()`, `regulator_register()`, and notifier/alias APIs.

## Integration Points

- Exports many `EXPORT_SYMBOL_GPL()` APIs used by regulator consumers and providers throughout the kernel.
- Provider drivers in this subset use `devm_regulator_register()` heavily.
- Consumer drivers use get/enable helpers to bind supply lifetime to device lifetime.
- IRQ helper integration lets provider drivers create managed fault/event notifiers.

## Risks

- `devm_regulator_bulk_put()` assumes `consumers[0].consumer` exists to find the owning device; callers must not pass an empty or uninitialized array.
- Managed action ordering matters: get-enable helpers rely on devres action order to disable before put.
- `_devm_regulator_get_enable()` calls `devm_regulator_put()` after `devm_add_action_or_reset()` failure; reset may already have disabled the regulator.
- `devm_regulator_register_notifier()` binds the devres object to `regulator->dev`, so lifetime follows the consumer regulator device rather than an explicit caller-supplied device.
- OF helpers are only compiled under `CONFIG_OF`; callers need appropriate guards or stubs from headers.

## Test and Build Signals

- Build with regulator consumer/provider APIs and with `CONFIG_OF` both enabled and disabled.
- Fault-injection tests should cover allocation failure, get failure, enable failure, action registration failure, and bulk partial-enable unwind.
- Provider tests should verify managed unregister happens on device detach.
- Consumer tests should verify early `devm_regulator_put()`, bulk put, alias unregister, notifier unregister, and IRQ helper cleanup.
