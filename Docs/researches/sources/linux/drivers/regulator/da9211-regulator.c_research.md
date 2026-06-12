# Research: sources/linux/drivers/regulator/da9211-regulator.c

## Purpose

`da9211-regulator.c` is the I2C regulator driver for the DA9211/DA9212/DA9213/DA9223/DA9214/DA9224/DA9215/DA9225 buck regulator family. It supports one or two buck outputs depending on hardware configuration, variant-specific current limits, DT/platform-data constraints, optional enable GPIOs, and over-current IRQ notifications.

## Important APIs and Data Structures

- `struct da9211` stores device, regmap, platform data, registered `rdev`s, regulator count, IRQ, and detected chip ID.
- `da9211_regmap_range[]` provides paged register access through `DA9211_REG_PAGE_CON`.
- `da9211_volatile_reg()` marks status/event registers volatile for regcache.
- Current-limit arrays differ for DA9211, DA9213, and DA9215 families.
- `da9211_buck_ops` implements mode, enable, voltage selector, voltage listing, and current-limit operations.
- `DA9211_BUCK()` builds descriptors for BUCKA and BUCKB.
- `da9211_matches[]` maps DT child names `BUCKA` and `BUCKB` to descriptors.

## Control Flow

Probe allocates state, initializes paged I2C regmap, reads `DA9211_REG_DEVICE_ID`, maps the raw ID to a supported chip family, obtains platform data or parses the `regulators` DT child, stores the IRQ number, initializes regulators, and finally requests the threaded IRQ if available.

DT parsing matches regulator child nodes, records init data and OF nodes, and optionally obtains nonexclusive `enable` GPIOs. Regulator initialization reads `DA9211_REG_CONFIG_E` to determine one-output or two-output hardware mode and rejects a mismatch against platform/DT regulator count. For each regulator it registers the descriptor, passes optional enable GPIO to the regulator core, and unmasks the corresponding over-current IRQ bit when IRQ support is active.

Mode get/set accesses each buck's configuration register and maps SLEEP/SYNC/AUTO to STANDBY/FAST/NORMAL. Current-limit helpers select the family-specific table and read or write the appropriate nibble in `DA9211_REG_BUCK_ILIM`.

The IRQ handler reads `DA9211_REG_EVENT_B`, sends over-current notifications for BUCKA and BUCKB, clears each handled bit by writing it back, and returns `IRQ_HANDLED` if either event was processed.

## Dependencies

- I2C, regmap with ranges/cache, regulator core, OF regulator helpers, GPIO consumers, and interrupts.
- Public platform data/enums from `linux/regulator/da9211.h`.
- Private register definitions in `da9211-regulator.h` and DT mode bindings.

## Integration Points

- I2C IDs and OF compatibles cover DA9211 through DA9225 aliases.
- Regulator child nodes are expected under `regulators` with names `BUCKA` and/or `BUCKB`.
- Optional `enable` GPIOs are handed from GPIO devres to the regulator core with `devm_gpiod_unhinge()`.
- Over-current hardware events are integrated with regulator notifier chains.

## Risks

- Only raw device IDs for DA9211, DA9213, and DA9215 are accepted, even though the ID table lists DA9212/DA9223/DA9214/DA9224/DA9225 aliases.
- `da9211_buck_set_mode()` lacks an explicit default error for unsupported regulator modes, so invalid modes can write mode value 0.
- DT regulator names are uppercase `BUCKA`/`BUCKB`; mismatched node naming prevents configuration.
- Regulator count must match `CONFIG_E` one-/two-buck hardware mode exactly.
- IRQ handler only reports over-current, not power-good or temperature bits also defined in the header.

## Test and Build Signals

- Build with I2C, OF, GPIO consumer, regmap, regulator, and IRQ support.
- Probe tests should cover accepted and rejected device IDs and one-buck/two-buck `CONFIG_E` combinations.
- Regulator tests should validate voltage selectors, current-limit nibbles for each chip family, mode get/set, and enable GPIO handling.
- IRQ tests should simulate BUCKA and BUCKB over-current event bits and verify clear writes plus notifier calls.
